# Installing Portworx Enterprise 3.7 on OpenShift (bare metal, local SSD, air-gapped)

| | |
|---|---|
| Portworx Enterprise | **3.7.2.1** (PX-StoreV2) |
| Portworx Operator | **26.5.1** |
| OpenShift | 4.18 – 4.22 (supported range for 3.7.2 per the Portworx support matrix) |
| Storage | Local SSD/NVMe disks in the worker nodes |
| Network | Air-gapped: the cluster pulls every image from your own registry |

**How to use this guide.** Follow the sections in order. Values in `<ANGLE_BRACKETS>` are yours to fill in (section 3 lists them). Commands use `oc`. Run each command, compare the result with the "Expected" line, and only then continue.

---

## Contents

1. [Portworx in five minutes](#1-portworx-in-five-minutes)
2. [Prerequisites](#2-prerequisites)
3. [Values to collect](#3-values-to-collect)
4. [Mirror the images into your registry](#4-mirror-the-images-into-your-registry)
5. [Prepare the install files (internet-connected host)](#5-prepare-the-install-files-internet-connected-host)
6. [Prepare the cluster](#6-prepare-the-cluster)
7. [Install the operator and create the Portworx cluster](#7-install-the-operator-and-create-the-portworx-cluster)
8. [Verify the installation](#8-verify-the-installation)
9. [Command-line tools](#9-command-line-tools)
10. [Create and test a volume](#10-create-and-test-a-volume)
11. [Troubleshooting](#11-troubleshooting)
12. [Sources](#12-sources)

---

## 1. Portworx in five minutes

Portworx turns the local disks of your worker nodes into one replicated storage pool and serves it to Kubernetes as persistent volumes.

| Piece | What it is | You will see |
|---|---|---|
| **Portworx Operator** | Kubernetes operator that installs and manages everything else | Deployment `portworx-operator` in namespace `portworx` |
| **StorageCluster** | The custom resource that describes your Portworx cluster (image, disks, features). You create one; the operator builds the cluster from it | `oc -n portworx get storagecluster` |
| **Portworx node pods** | One pod per storage node. The pod runs `oci-monitor`, which pulls the `px-enterprise` image onto the node and starts the Portworx service on the host. The service keeps its state in `/opt/pwx` and `/etc/pwx` on the node | Pods `<storagecluster-name>-<id>` (with the StorageCluster in section 5.3: `px-cluster-<id>`) |
| **Storage pool** | Built from your data disks. With **PX-StoreV2** (the default for 3.7) a separate **metadata device** (at least 64 GB) holds pool metadata | `pxctl service pool show` |
| **Internal KVDB** | Portworx's own key-value store (cluster state). Runs on **three** storage nodes. With PX-StoreV2 its data is on the **metadata disk**. Uses TLS certificates issued by **cert-manager**, which Portworx deploys in its own namespace | Pods `portworx-kvdb-*`, `cert-manager-*` |
| **CSI driver** | Lets OpenShift provision and attach Portworx volumes (`pxd.portworx.com`) | Pods `px-csi-ext-*`, `portworx-api-*` |
| **Stork** | Storage-aware scheduler extension (places pods near their data) | Pods `stork-*`, `stork-scheduler-*` |
| **Replication (HA)** | A StorageClass parameter `repl` = number of copies of each volume on different nodes | `pxctl volume inspect` |
| **`pxctl`** | Portworx CLI. Run it inside a node pod with `oc exec` | See sections 8 and 9 |

---

## 2. Prerequisites

### 2.1 Cluster and nodes

- [ ] OpenShift 4.18–4.22 (or 5.0), with at least **3 worker nodes** that will store data. Control-plane nodes are not used. https://docs.portworx.com/portworx-enterprise/support-matrix/supported-kubernetes-versions
- [ ] Node kernel on the supported list. https://docs.portworx.com/portworx-enterprise/support-matrix/supported-kernels
  In an air gap the `px-enterprise` image must contain precompiled modules for your node kernel: the nodes cannot download newer ones from `mirrors.portworx.com`, and Portworx fails to start on a newer kernel. Before every OpenShift upgrade and before node kernel updates, run the Portworx `pxfslib` update (the image is row 9 of section 4.1). https://docs.portworx.com/portworx-enterprise/how-to-guides/pxlibupdate
- [ ] Per storage node (PX-StoreV2): **8 CPU cores and 8 GB RAM minimum** (16 / 16 recommended), kernel 4.20 or later, `/var` with 30 GB free, `/opt` with 20 GB free, swap disabled. https://docs.portworx.com/portworx-enterprise/platform/prerequisites
- [ ] **NTP**: all nodes synchronized. Time drift between nodes "can cause unexpected behavior". https://docs.portworx.com/portworx-enterprise/platform/prerequisites
- [ ] **Network**: 10 Gbps recommended, 1 Gbps minimum (prerequisites page). For the data interface Portworx recommends at least 10 Gb/s and latency below 5 ms. Portworx uses **one** data interface (`network.dataInterface`; `auto` picks the first routable interface). If a node has several NICs, give Portworx a **bonded** interface; for LACP bonds set the Linux bonding `xmit_hash_policy` to `layer3+4`, because the default `layer2` sends traffic between two hosts over a single link. https://docs.portworx.com/portworx-enterprise/operations/tune-performance
- [ ] Free space for images on every node: the `px-enterprise` image alone is about **1.9 GB**.
- [ ] `cert-manager` is **not** already installed (Portworx deploys its own). This guide assumes that case. If your cluster already has one, consult the Portworx documentation or Portworx support before you continue. Check: `oc get crd | grep -i cert-manager`.
- [ ] Only one Prometheus Operator per cluster if you later choose Portworx-managed monitoring. This guide uses OpenShift's own monitoring (section 6.4).

### 2.2 Disks

Each storage node needs **two** unused block devices (more are allowed):

| Device | Minimum | Purpose |
|---|---|---|
| Data disk | 8 GB (128 GB recommended) | Storage pool |
| Metadata disk | **64 GB** and at least **450 IOPS** (150 GB if the disk's IOPS depend on its size) | PX-StoreV2 metadata **and the internal KVDB data** |

The disks must be blank: no partitions, no filesystem, not mounted, **not the OS disk**. Disks that were used by an earlier Portworx installation still carry its signatures and must be wiped first. Use the **same device names on every node** (for example `/dev/nvme0n1` and `/dev/nvme0n2`), because one StorageCluster spec covers all nodes.

**KVDB.** The internal KVDB runs on three storage nodes and needs a dedicated drive. With **PX-StoreV2 that drive is the metadata disk**: "for PX-StoreV2, you must use the metadata drive", and every node needs one. You therefore do **not** configure a separate KVDB device. A separate KVDB device (32 GB and 450 IOPS minimum, or 150 GB) applies only to PX-StoreV1. Check your disks against the 450 IOPS figure. By default Portworx picks the three KVDB nodes itself; to choose them, see section 7.2. https://docs.portworx.com/portworx-enterprise/concepts/kvdb-for-portworx/internal-kvdb

Check each node (read-only):

```bash
oc debug node/<node> -- chroot /host lsblk -d -o NAME,SIZE,ROTA,TYPE
oc debug node/<node> -- chroot /host lsblk -f /dev/<data-disk> /dev/<metadata-disk>
oc debug node/<node> -- chroot /host wipefs -n /dev/<data-disk> /dev/<metadata-disk>
```

Expected: the right sizes; `lsblk -f` shows no child rows and no FSTYPE; `wipefs -n` prints nothing.

### 2.3 Network ports

Portworx nodes talk to each other directly (host networking). Open these between all storage nodes (OpenShift column of the Portworx port table). https://docs.portworx.com/portworx-enterprise/platform/prerequisites

| Port | Use |
|---|---|
| 17001 | Management (REST) |
| 17002 | Gossip (TCP **and** UDP) |
| 17003 | Data |
| 17004 | RPC |
| 17009, 17010, 17011 | gRPC / namespace driver / diagnostics |
| 17015, 17016 | Internal KVDB peer/client |
| 17017, 17018, 17019 | SDK gRPC / gateway / health |
| 17024 | Node liveness (only with dynamic pools) |

Telemetry ports (17021, 20001, 20002) are not needed in an air gap. For RWX volumes: a ReadWriteMany PVC creates a *sharedv4 service* volume by default, which uses NFSv4 and needs only port **2049**. Plain *sharedv4* volumes use NFSv3 by default and need **111, 2049 and 20048** (TCP and UDP); if your distribution picks a random mountd port, assign the NFS ports manually. Details: https://docs.portworx.com/portworx-enterprise/provision-storage/create-pvcs/open-nfs-ports

### 2.4 Registry

- [ ] A registry reachable from **all OpenShift nodes**, trusted by the nodes (CA configured in OpenShift if it uses an internal CA).
- [ ] A **project / repository path** in it for the Portworx images (example `registry.example.internal:5000/portworx`). All 38 images go into this one path (section 4).
- [ ] Credentials that can push, and (if the registry requires authentication) credentials for pulling, as a Docker config JSON file.

### 2.5 Machines you need

| Machine | Needs |
|---|---|
| **Connected host** (internet) | Linux **amd64**, a container tool (Docker or Podman, see the note in 4.2), `curl`, about 25 GB free disk (images plus the archive), access to docker.io, quay.io, registry.k8s.io and install.portworx.com. A browser if you use Portworx Central (section 5.3). |
| **Air-gapped host** | About 25 GB free disk, a container tool, `oc` logged in to the cluster, network access to your registry and to the OpenShift API. |
| Transfer medium | Whatever you use to move files into the air gap. The image archive is about **9 GB** (uncompressed). |

---

## 3. Values to collect

| Placeholder | Meaning | Example |
|---|---|---|
| `<MIRROR>` | Registry host[:port] **and** project path, no `http://` | `registry.example.internal:5000/portworx` |
| `<K8S_VERSION>` | Exact Kubernetes version of your cluster: `oc version`, "Kubernetes Version" without the `v` | `1.31.8` |
| `<PULL_SECRET>` | Name of the pull secret you create in section 6.2 | `px-registry-secret` |
| `<DOCKER_CONFIG_JSON>` | Path to a Docker config JSON file holding **only** your registry credential | `/secure/px-dockerconfig.json` |
| `<DATA_DEVICE>` | Data disk path, same on all nodes | `/dev/nvme0n2` |
| `<METADATA_DEVICE>` | Metadata disk path (at least 64 GB), same on all nodes | `/dev/nvme0n1` |

Keep credentials out of command lines and shell history: build `<DOCKER_CONFIG_JSON>` with your registry login tooling and reference the file.

---

## 4. Mirror the images into your registry

### 4.1 The image list

Portworx generates this list for version 3.7.2.1 (`https://install.portworx.com/3.7.2.1/images?kbver=<K8S_VERSION>`). Mirror **all 38**. Keep every tag exactly as shown.

**Target naming rule (flattened).** Each image goes to `<MIRROR>/<image-name>:<tag>`: drop the source registry and any path (`portworx/`, `openstorage/`, `sig-storage/`, `nginx/`, `prometheus/`, ...) and keep only the last component. Example: `docker.io/portworx/px-enterprise:3.7.2.1` → `<MIRROR>/px-enterprise:3.7.2.1`. No two images share a name, so nothing collides. The Portworx operator and install manifests are configured in sections 5 and 7 to look up images in exactly this layout.

**Only two entries depend on your cluster:** `kube-scheduler-amd64` and `kube-controller-manager-amd64` use your `<K8S_VERSION>`. All other entries are the same for every Kubernetes version.

| # | Source image (pull from) | Target (push to) | Role |
|--:|---|---|---|
| 1 | `docker.io/portworx/px-enterprise:3.7.2.1` | `<MIRROR>/px-enterprise:3.7.2.1` | Portworx runtime, pulled onto each node by oci-monitor |
| 2 | `docker.io/portworx/oci-monitor:3.7.2.1` | `<MIRROR>/oci-monitor:3.7.2.1` | Portworx node pod: installs and starts Portworx |
| 3 | `docker.io/portworx/px-operator:26.5.1` | `<MIRROR>/px-operator:26.5.1` | Portworx Operator |
| 4 | `docker.io/openstorage/stork:26.5.1` | `<MIRROR>/stork:26.5.1` | Stork scheduler extension |
| 5 | `docker.io/openstorage/cmdexecutor:26.5.1` | `<MIRROR>/cmdexecutor:26.5.1` | Stork component |
| 6 | `docker.io/portworx/autopilot:1.6.1` | `<MIRROR>/autopilot:1.6.1` | Autopilot (optional feature) |
| 7 | `docker.io/portworx/cluster-diags:3.7.2` | `<MIRROR>/cluster-diags:3.7.2` | Diagnostics collection |
| 8 | `docker.io/portworx/px-cache-agent:1.2.1` | `<MIRROR>/px-cache-agent:1.2.1` | Portworx cache agent |
| 9 | `docker.io/portworx/px-lib:pxfslibs-3.7.2.1-mver12-update` | `<MIRROR>/px-lib:pxfslibs-3.7.2.1-mver12-update` | `pxfslib` update for OpenShift upgrades |
| 10 | `docker.io/portworx/px-integration-operator:1.1.2-ea` | `<MIRROR>/px-integration-operator:1.1.2-ea` | Integration operator |
| 11 | `docker.io/portworx/px-fusion:1.1.2-ea` | `<MIRROR>/px-fusion:1.1.2-ea` | Fusion controller |
| 12 | `docker.io/portworx/portworx-dynamic-plugin:2.4.2` | `<MIRROR>/portworx-dynamic-plugin:2.4.2` | OpenShift console plugin |
| 13 | `docker.io/nginx/nginx-unprivileged:alpine-slim` | `<MIRROR>/nginx-unprivileged:alpine-slim` | Console plugin proxy |
| 14 | `docker.io/portworx/ccm-go:1.4.82` | `<MIRROR>/ccm-go:1.4.82` | Telemetry |
| 15 | `docker.io/portworx/realtime-metrics:1.0.41` | `<MIRROR>/realtime-metrics:1.0.41` | Telemetry |
| 16 | `docker.io/portworx/edge-envoy:2.0.156` | `<MIRROR>/edge-envoy:2.0.156` | Telemetry proxy |
| 17 | `docker.io/portworx/log-upload:1.1.181` | `<MIRROR>/log-upload:1.1.181` | Log uploader |
| 18 | `docker.io/portworx/px-pure-csi-driver:26.3.1` | `<MIRROR>/px-pure-csi-driver:26.3.1` | CSI |
| 19 | `docker.io/portworx/px-pure-csi-migrator:26.3.1` | `<MIRROR>/px-pure-csi-migrator:26.3.1` | CSI |
| 20 | `docker.io/portworx/px-pure-csi-attacher:26.3.1` | `<MIRROR>/px-pure-csi-attacher:26.3.1` | CSI |
| 21 | `docker.io/portworx/px-pure-csi-telemetry:26.3.1` | `<MIRROR>/px-pure-csi-telemetry:26.3.1` | CSI |
| 22 | `registry.k8s.io/sig-storage/livenessprobe:v2.20.0` | `<MIRROR>/livenessprobe:v2.20.0` | CSI sidecar |
| 23 | `registry.k8s.io/sig-storage/csi-node-driver-registrar:v2.18.0` | `<MIRROR>/csi-node-driver-registrar:v2.18.0` | CSI sidecar |
| 24 | `registry.k8s.io/sig-storage/csi-provisioner:v6.4.0` | `<MIRROR>/csi-provisioner:v6.4.0` | CSI sidecar |
| 25 | `registry.k8s.io/sig-storage/csi-resizer:v2.3.0` | `<MIRROR>/csi-resizer:v2.3.0` | CSI sidecar |
| 26 | `registry.k8s.io/sig-storage/csi-snapshotter:v8.7.0` | `<MIRROR>/csi-snapshotter:v8.7.0` | CSI sidecar |
| 27 | `registry.k8s.io/sig-storage/snapshot-controller:v8.7.0` | `<MIRROR>/snapshot-controller:v8.7.0` | CSI snapshot controller |
| 28 | `quay.io/prometheus/prometheus:v3.15.1` | `<MIRROR>/prometheus:v3.15.1` | Portworx-managed monitoring |
| 29 | `quay.io/prometheus-operator/prometheus-operator:v0.94.2` | `<MIRROR>/prometheus-operator:v0.94.2` | Portworx-managed monitoring |
| 30 | `quay.io/prometheus-operator/prometheus-config-reloader:v0.94.2` | `<MIRROR>/prometheus-config-reloader:v0.94.2` | Portworx-managed monitoring |
| 31 | `quay.io/prometheus/alertmanager:v0.34.2` | `<MIRROR>/alertmanager:v0.34.2` | Portworx-managed monitoring |
| 32 | `quay.io/jetstack/cert-manager-controller:v1.21.3` | `<MIRROR>/cert-manager-controller:v1.21.3` | cert-manager (KVDB TLS) |
| 33 | `quay.io/jetstack/cert-manager-webhook:v1.21.3` | `<MIRROR>/cert-manager-webhook:v1.21.3` | cert-manager |
| 34 | `quay.io/jetstack/cert-manager-cainjector:v1.21.3` | `<MIRROR>/cert-manager-cainjector:v1.21.3` | cert-manager |
| 35 | `quay.io/jetstack/cert-manager-acmesolver:v1.21.3` | `<MIRROR>/cert-manager-acmesolver:v1.21.3` | cert-manager |
| 36 | `registry.k8s.io/kube-scheduler-amd64:v<K8S_VERSION>` | `<MIRROR>/kube-scheduler-amd64:v<K8S_VERSION>` | Stork scheduler |
| 37 | `registry.k8s.io/kube-controller-manager-amd64:v<K8S_VERSION>` | `<MIRROR>/kube-controller-manager-amd64:v<K8S_VERSION>` | Kubernetes component listed by Portworx |
| 38 | `registry.k8s.io/pause:3.1` | `<MIRROR>/pause:3.1` | Pause container |

This installation uses telemetry off, OpenShift monitoring instead of Portworx-managed monitoring, and no Autopilot, so some of these images are not started. Mirror the whole set anyway: it is what Portworx generates for air-gapped installs, and it means enabling a feature later does not need another transfer.

### 4.2 Pull, transfer, push

Use whatever tooling you normally use for registries. The commands below use Docker; Podman and tools such as `skopeo` can do the same.

**Important for Docker.** Docker 29 uses the containerd image store by default. On that store, `docker save` can export **only the manifest** (about 10 KB, no layers) for some images (observed with the four `cert-manager-*` images), and a later `docker tag`/`push` then fails with `failed to read config content: NotFound`. The archive looks normal, because the other images are fine. Before you start, check `docker info -f '{{.DriverStatus}}'`. If it shows `io.containerd.snapshotter.v1`, switch to the classic store and restart Docker:

```bash
echo '{"features": {"containerd-snapshotter": false}}' | sudo tee /etc/docker/daemon.json
sudo systemctl restart docker
```

Images pulled before the switch are not visible afterwards; pull again.

**On the connected host**, for each image in the table (amd64 only, since the nodes are amd64):

```bash
docker pull --platform linux/amd64 <source image>
```

Save them all into one archive (list every source reference from the table as an argument) and record a checksum:

```bash
docker save -o px-images.tar <source image 1> <source image 2> ... <source image 38>
sha256sum px-images.tar > px-images.tar.sha256
```

Check that every image is complete. Each line must print `amd64`:

```bash
docker image inspect <source image> -f '{{.Architecture}}'
```

An empty result means the image is incomplete: fix the Docker store (above) and pull again.

**Transfer** `px-images.tar` and `px-images.tar.sha256` into the air gap.

**On the air-gapped host:**

```bash
sha256sum -c px-images.tar.sha256
docker load -i px-images.tar
```

Repeat the completeness check, then for each row tag and push (log in to your registry first with your normal procedure):

```bash
docker tag <source image> <target image>
docker push <target image>
docker rmi <target image>        # removes only the temporary tag
```

Example for row 1:

```bash
docker tag docker.io/portworx/px-enterprise:3.7.2.1 <MIRROR>/px-enterprise:3.7.2.1
docker push <MIRROR>/px-enterprise:3.7.2.1
```

If your connected host can reach your registry directly, skip the archive and push from the connected host.

### 4.3 Confirm the mirror

In your registry UI or API, confirm that **38 repositories with the exact tags above** exist under `<MIRROR>`. A missing or mistyped tag shows up later as `ImagePullBackOff`. From the air-gapped host (after `docker login` if your registry needs it) you can also check each image; it must succeed for all 38 target references from section 4.1:

```bash
docker manifest inspect <MIRROR>/<image-name>:<tag> > /dev/null && echo OK
```

If your registry restricts pulls, make sure the nodes' pull secret (section 6.2) can read every repository.

---

## 5. Prepare the install files (internet-connected host)

Three files come from Portworx. Create them on the connected host and move them into the air gap with the images.

### 5.1 Version manifest (`versions.yaml`)

```bash
curl -o versions.yaml "https://install.portworx.com/3.7.2.1/version?kbver=<K8S_VERSION>&opver=26.5.1"
```

Do **not** edit it when all images are in one registry path as described above: the StorageCluster setting `customImageRegistry` redirects every image. (Edit it only if you split the images across several registries; then leave `customImageRegistry` empty.) https://docs.portworx.com/portworx-enterprise/platform/install/bare-metal/kubernetes-airgap

Check that the manifest contains the three Kubernetes entries (the Portworx page says they "may not appear"):

```bash
grep -nE 'kubeScheduler|kubeControllerManager|pause' versions.yaml
```

Expected: all three lines are present. If one is missing, add it in the same format as the other entries, with the upstream name and your Kubernetes version, for example `kubeScheduler: registry.k8s.io/kube-scheduler-amd64:v<K8S_VERSION>`, `kubeControllerManager: registry.k8s.io/kube-controller-manager-amd64:v<K8S_VERSION>`, `pause: registry.k8s.io/pause:3.1`; they are mirrored in section 4.1 (rows 36–38) and `customImageRegistry` redirects them.

### 5.2 Operator manifest (`px-operator.yaml`)

```bash
curl -o px-operator.yaml "https://install.portworx.com/3.7.2.1?comp=pxoperator&kbver=<K8S_VERSION>&ns=portworx&reg=<MIRROR>"
grep -n 'image:' px-operator.yaml
```

Expected: `image: <MIRROR>/px-operator:26.5.1` (the operator image in your mirror). `ns=portworx` makes the manifest create the `portworx` namespace; without it the operator would install in `kube-system`.

Review the file before applying it: it contains a ClusterRole and ClusterRoleBinding for the operator.

### 5.3 StorageCluster (`storagecluster.yaml`)

**Option A (recommended): generate it in Portworx Central.** From a browser with internet access: https://central.portworx.com → *Portworx Enterprise* → *Generate Cluster Spec*. Choose Portworx version **3.7.2.1**, platform **DAS/SAN**, distribution **OpenShift 4+**, click **Customize**, and enter:

| Tab | Setting | Value |
|---|---|---|
| Basic | KVDB | Built-in (leave *Deploy Cert-Manager* checked unless one exists) |
| Storage | Disks | *Manually specify disks*: `<DATA_DEVICE>` |
| Storage | PX-StoreV2 | Selected. **Metadata Path:** `<METADATA_DEVICE>` |
| Storage | KVDB device | Not used with PX-StoreV2: the internal KVDB uses the metadata path. If Central shows *Skip KVDB device* or *KVDB device* fields, leave the defaults |
| Network | Data / Management interface, Starting port | Defaults (`auto`, `17001`) with one NIC. With several NICs enter your bonded data interface (section 2.1) |
| Deployment | Distribution | OpenShift 4+ |
| Deployment | Kubernetes Docker Registry Secret | `<PULL_SECRET>` (both fields with that label) |
| Deployment | Enable Stork | Checked |
| Deployment | Enable Monitoring | Checked, **User Managed** |
| Deployment | Enable Telemetry | **Unchecked** (it is checked by default) |
| Deployment | Custom Container Registry Location | `<MIRROR>` |
| Deployment | Image Pull Policy | `IfNotPresent` |
| Security | Enable Authorization | Per your security policy |

Click **Finish**, give the spec a name, **Download .yaml**. Then **check the downloaded file**; Central can write an image tag (for example `oci-monitor:3.7.2`) that is not in the mirrored set (`3.7.2.1`):

```bash
grep -nE 'image:|customImageRegistry|imagePullSecret|imagePullPolicy|systemMetadataDevice|devices:|telemetry' -A1 storagecluster.yaml
```

Required results:

- `spec.image` is `docker.io/portworx/oci-monitor:3.7.2.1`. The tag must be `3.7.2.1`, matching your mirror. Correct the file if Central wrote another tag.
- `customImageRegistry: <MIRROR>`, `imagePullSecret: <PULL_SECRET>`, `imagePullPolicy: IfNotPresent`.
- `devices` lists `<DATA_DEVICE>`, `systemMetadataDevice` is `<METADATA_DEVICE>`.
- Telemetry `enabled: false`.
- `spec.image` keeps the `docker.io/portworx/` prefix. That is intended: the operator and oci-monitor replace the registry with `customImageRegistry` (section 8.2 verifies it).

**Option B: use this file.** It contains the fields Central generates for the inputs above. Replace the placeholders:

```yaml
apiVersion: core.libopenstorage.org/v1
kind: StorageCluster
metadata:
  name: px-cluster
  namespace: portworx
  annotations:
    portworx.io/is-openshift: "true"
    portworx.io/misc-args: " -T px-storev2 "
spec:
  image: docker.io/portworx/oci-monitor:3.7.2.1
  imagePullPolicy: IfNotPresent
  customImageRegistry: <MIRROR>
  imagePullSecret: <PULL_SECRET>
  kvdb:
    internal: true
    enableTLS: true
  storage:
    devices:
      - <DATA_DEVICE>
    systemMetadataDevice: <METADATA_DEVICE>
  secretsProvider: k8s
  startPort: 17001
  stork:
    enabled: true
    args:
      webhook-controller: "true"
  csi:
    enabled: true
  monitoring:
    telemetry:
      enabled: false
    prometheus:
      exportMetrics: true
  certManager:
    enabled: true
```

The annotation `portworx.io/is-openshift: "true"` is required because the operator is installed from a manifest, not from the OpenShift catalog. The annotation `portworx.io/misc-args: " -T px-storev2 "` requests PX-StoreV2.

Move `versions.yaml`, `px-operator.yaml` and `storagecluster.yaml` into the air gap.

---

## 6. Prepare the cluster

On the air-gapped host. First confirm where you are:

```bash
oc config current-context
oc whoami
oc get nodes
```

Expected: the right cluster, a cluster-admin user, all nodes `Ready`.

### 6.1 Namespace

```bash
oc create namespace portworx
```

(The operator manifest in 7.1 also declares this namespace, so `oc apply` later reports it as `configured`.)

### 6.2 Registry pull secret

Create the secret from your Docker config JSON file (do not type the password on the command line):

```bash
oc -n portworx create secret generic <PULL_SECRET> \
  --type=kubernetes.io/dockerconfigjson \
  --from-file=.dockerconfigjson=<DOCKER_CONFIG_JSON>
```

Expected: `secret/<PULL_SECRET> created`. Portworx pods use this secret through `imagePullSecret` in the StorageCluster. The operator Deployment itself does not: if your registry requires authentication, also run the following after step 7.1 (the ServiceAccount is created by `px-operator.yaml`), and restart the operator pod if it is already in `ImagePullBackOff`:

```bash
oc -n portworx secrets link portworx-operator <PULL_SECRET> --for=pull
```

If the registry certificate is signed by an internal CA, the OpenShift nodes must trust it (`image.config.openshift.io/cluster`, `additionalTrustedCA`).

### 6.3 Version manifest

```bash
oc -n portworx create configmap px-versions --from-file=versions.yaml
```

Expected: `configmap/px-versions created`. The operator reads image versions from this ConfigMap, which is what lets it work without reaching `install.portworx.com`. To change it later: `oc -n portworx create configmap px-versions --from-file=versions.yaml --dry-run=client -o yaml | oc apply -f -`.

### 6.4 OpenShift user-workload monitoring

Portworx publishes metrics to OpenShift's monitoring (ServiceMonitor and PrometheusRule objects). Enable user-workload monitoring. First check whether the ConfigMap exists; if it does, **merge** this setting into it instead of replacing it.

```bash
oc -n openshift-monitoring get configmap cluster-monitoring-config
```

If it does not exist, create it:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-monitoring-config
  namespace: openshift-monitoring
data:
  config.yaml: |
    enableUserWorkload: true
```

```bash
oc diff -f cluster-monitoring-config.yaml
oc apply -f cluster-monitoring-config.yaml
oc -n openshift-user-workload-monitoring get pods
```

If the ConfigMap already exists with `enableUserWorkload: true`, `oc diff` prints nothing and no change is needed.

Expected (about a minute): `prometheus-operator`, `prometheus-user-workload-0/1` and `thanos-ruler-user-workload-0/1` Running.

### 6.5 If you plan to use sharedv4 (RWX) volumes

NFS client packages and ports must be available on all workers first (Portworx documents an `px-repo` helper image for air gaps). Follow https://docs.portworx.com/portworx-enterprise/platform/install/bare-metal/openshift-airgap before creating the StorageCluster.

---

## 7. Install the operator and create the Portworx cluster

### 7.1 Operator

```bash
oc apply -f px-operator.yaml --dry-run=server
oc apply -f px-operator.yaml
oc -n portworx rollout status deployment/portworx-operator
oc -n portworx get deployment portworx-operator -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

Expected: the dry run lists a Namespace, ServiceAccount, ClusterRole, ClusterRoleBinding and Deployment; the rollout completes; the image is `<MIRROR>/px-operator:26.5.1`. Because the namespace was created with `oc create` in 6.1, `oc apply` also prints a warning that `namespaces/portworx` lacks the `last-applied-configuration` annotation; it is harmless and the namespace is reported as `configured`. A few seconds later `oc get crd | grep libopenstorage` lists `storageclusters.core.libopenstorage.org` and `storagenodes.core.libopenstorage.org`.

### 7.2 Plan your device list again

Before creating the StorageCluster, re-check that `<DATA_DEVICE>` and `<METADATA_DEVICE>` are the intended **blank** disks on **every** worker (section 2.2). Portworx will claim them.

**Optional: choose the KVDB nodes.** By default Portworx picks the three nodes that run the internal KVDB. To pin them (useful when you have more than three storage nodes), label the nodes before creating the StorageCluster:

```bash
oc label nodes <node1> <node2> <node3> px/metadata-node=true
```

`px/metadata-node=false` excludes a node. If at least one node has `=true`, unlabeled nodes are excluded. Any other value stops the KVDB from starting on that node. With PX-StoreV2 every node still needs a metadata disk. https://docs.portworx.com/portworx-enterprise/concepts/kvdb-for-portworx/internal-kvdb

### 7.3 Create the StorageCluster

```bash
oc -n portworx diff -f storagecluster.yaml
oc -n portworx apply -f storagecluster.yaml --dry-run=server
oc -n portworx apply -f storagecluster.yaml
```

Expected: `storagecluster.core.libopenstorage.org/<name> created`. (`oc diff` exits with code 1 when it shows differences; that is normal here.)

### 7.4 Wait

```bash
oc -n portworx get storagecluster
oc -n portworx get storagenodes
oc -n portworx get pods -o wide
```

What to expect on nodes that do not have the images yet (all images already in the mirror):

| Time | State |
|---|---|
| 0–1 min | StorageCluster `Initializing` (it can briefly show `Degraded` first). Stork and Stork-scheduler pods start, then `cert-manager-*` pods |
| 1–10 min | `px-cluster-*` pods can stay in `ContainerCreating` with the event `MountVolume.SetUp failed for volume "kvdbcerts": secret "internal-kvdb-tls-secret" not found`. cert-manager events show `ErrInitIssuer ... internal-kvdb-ca-secret not found`. **This is normal while cert-manager finishes starting** (up to about 9 minutes), then the certificates are issued and the pods continue. Do not delete anything |
| ~10–13 min | `px-cluster-*` pods pull `px-enterprise` (1.9 GB) and start. StorageCluster `Running`, StorageNodes `Online` |
| ~13–20 min | `portworx-api-*`, `px-csi-ext-*` and `px-cache-agent-*` show `CrashLoopBackOff` until Portworx itself is up; they then recover on their next automatic restart (Kubernetes restart back-off grows up to 5 minutes). `portworx-kvdb-*` pods appear |

Timing varies with image caching and cert-manager start-up. On nodes that already hold the images, the whole sequence can finish in 4–10 minutes, the `internal-kvdb-tls-secret not found` wait may not occur, and the same pods still restart a few times before they are ready. Portworx may also log `Node is not in quorum` alerts during the first minutes; they clear once the nodes join. Judge progress by the pod and StorageNode states, not by the clock.

Wait until every pod in the namespace is `Running` and fully ready before continuing.

---

## 8. Verify the installation

### 8.1 Objects

```bash
oc -n portworx get storagecluster
oc -n portworx get storagenodes
oc -n portworx get pods
```

Expected:

- StorageCluster `STATUS` `Running`, `VERSION` `3.7.2.1`.
- One StorageNode per storage worker, all `Online`.
- Pods all ready: `portworx-api-*` (one per node, 2/2), `portworx-kvdb-*` (1/1), `portworx-operator-*`, `px-cache-agent-*`, `px-cluster-*` (one per node, 1/1), `px-csi-ext-*` (3/3 each), `stork-*`, `stork-scheduler-*`, and `cert-manager-*` (3 pods).

### 8.2 Every image came from your mirror

Image references of the pods:

```bash
oc -n portworx get pods -o jsonpath='{range .items[*]}{range .spec.containers[*]}{.image}{"\n"}{end}{range .spec.initContainers[*]}{.image}{"\n"}{end}{end}' | sort -u | grep -v '^<MIRROR>/' || echo "all images from the mirror"
```

Expected: `all images from the mirror`. The `px-enterprise` image is pulled by oci-monitor onto each node; confirm it too:

```bash
oc -n portworx logs <px-cluster-pod> -c portworx | grep -E 'installing PX-OCI|Pulling image'
oc debug node/<node> -q -- chroot /host crictl images | grep px-enterprise
```

Expected: `installing PX-OCI from <MIRROR>/px-enterprise:3.7.2.1` and the image listed with your registry path. The `Pulling image <MIRROR>/px-enterprise:3.7.2.1` line appears only when the node does not already have the image.

Any image under `docker.io/portworx`, `docker.io/openstorage`, `registry.k8s.io` or `quay.io` is a configuration error: it would fail in an air gap.

### 8.3 Portworx status

```bash
oc -n portworx get pods -o wide | grep px-cluster
oc exec <px-cluster-pod> -n portworx -c portworx -- /opt/pwx/bin/pxctl status
oc exec <px-cluster-pod> -n portworx -c portworx -- /opt/pwx/bin/pxctl service pool show
oc exec <px-cluster-pod> -n portworx -c portworx -- /opt/pwx/bin/pxctl cluster provision-status
```

Expected in `pxctl status` (example values; sizes depend on your disks):

```text
Status: PX is operational
Telemetry: Disabled
License: Trial (expires in 31 days)
...
Local Storage Devices: 1 device
    0:0  <DATA_DEVICE>      STORAGE_MEDIUM_NVME  100 GiB
Metadata Device:
    1    <METADATA_DEVICE>  STORAGE_MEDIUM_NVME  64 GiB
...
Total Nodes: 3 node(s) with storage (3 online)
... Yes(PX-StoreV2) ... Online  Up
```

- Every storage node shows `Yes(PX-StoreV2)`. If a node shows `Yes` without `(PX-StoreV2)`, the cluster fell back to PX-StoreV1 (pre-flight failed on a node): re-check the metadata device size and that the disks are blank.
- `service pool show` reports `Type: PX-StoreV2`, `Status: Online`.
- For example, 100 GiB data disks give about 86 GiB usable per node. Virtual NVMe disks are reported as `STORAGE_MEDIUM_NVME`.
- The license on a new cluster is a trial (31 days). Contact Portworx about production licensing.

### 8.4 Monitoring objects

```bash
oc -n portworx get servicemonitor,prometheusrule
```

Expected: ServiceMonitors `portworx`, `portworx-operator-metrics`, `px-cache-agent`, `stork`, and PrometheusRules `portworx` and `px-cache-agent-rules` (the latter appears a few minutes later). A further rule, `px-cache-agent-top-consumer-rules`, is created in namespace `openshift-monitoring`.

### 8.5 OpenShift console

With the operator installed from the manifest, no Portworx console plugin is registered (`oc get consoleplugin` lists only OpenShift's own). The Portworx console dashboard is therefore not available in this setup; use `pxctl` and the monitoring objects. Ask Portworx support if you need the console plugin in an air gap.

---

## 9. Command-line tools

| Tool | What for | Install needed? |
|---|---|---|
| `pxctl` | Day-to-day Portworx administration: status, pools, volumes | **No.** It is inside every Portworx node pod. Use it with `oc exec` (9.1) |
| PX CLI (`px`, `kubectl px`) | Portworx's standalone CLI that talks to the cluster through your kubeconfig. Includes a `pxctl` component | Optional. Download from Portworx Central on the connected VM (9.2) |
| `storkctl` | Stork operations such as disaster recovery and migration | Optional. Not needed for the install in this guide (9.3) |

### 9.1 `pxctl` (nothing to install)

Every command in sections 8 and 10 runs `pxctl` inside a `px-cluster-*` pod:

```bash
oc exec <px-cluster-pod> -n portworx -c portworx -- /opt/pwx/bin/pxctl status
```

To avoid looking up the pod name each time, define a shell function on the admin VM (add it to your shell profile to keep it):

```bash
pxctl() { oc exec -n portworx "$(oc get pods -n portworx -o name | grep '^pod/px-cluster' | head -1)" -c portworx -- /opt/pwx/bin/pxctl "$@"; }
```

Then `pxctl status`, `pxctl service pool show`, `pxctl volume list`, `pxctl --version` work as in the examples. The function uses the first `px-cluster` pod it finds; any node pod gives the same cluster-wide answer. `pxctl --version` prints `3.7.2.1-<build> (OCI)`.

### 9.2 Standalone PX CLI (optional)

Documented at https://docs.portworx.com/px-cli/install-px-cli. It needs Portworx Enterprise 3.3 or later (this guide installs 3.7.2.1) and a valid kubeconfig that can reach the cluster. It is **not** distributed on a public URL: you must sign in to Portworx Central, so this step cannot be scripted.

**On the connected VM**

1. Open https://central.portworx.com in a browser and sign in.
2. In the left sidebar select **Support**.
3. In **Downloads**, choose the **PX CLI** binary for **Linux 64-bit** (the archive name depends on the release; this guide does not assume one).
4. Record a checksum and copy the archive into the air gap with your other files:

   ```bash
   sha256sum <downloaded-filename> > px-cli.sha256
   ```

**On the air-gapped VM**

```bash
sha256sum -c px-cli.sha256
tar -xzf <downloaded-filename>
sudo cp px/bin/* /usr/local/bin/
sudo chmod +x /usr/local/bin/px*
px version
px component list
```

Expected: `px version` prints a client version, and `px component list` shows `px-csi`, `px-pxe`, `px-pxb`, `px-pxctl` under `/usr/local/bin`.

Use it against the cluster with the same kubeconfig you use for `oc` (`export KUBECONFIG=<path>`; check `oc config current-context`):

```bash
px pxe describe cluster
px pxe get cluster
```

Both are the Portworx documentation's own examples, and the documentation states the CLI behaves identically as a standalone binary (`px`) and as a `kubectl` plugin (`kubectl px`). Whether the CLI needs any internet access at run time is not documented; check it on the air-gapped VM before relying on it, and keep using `oc exec ... pxctl` (9.1) as the fallback.

### 9.3 `storkctl` (optional)

`storkctl` is shipped inside the Stork image and pod, under `/storkctl/<os>/storkctl` (`linux`, `darwin` and `windows` builds exist). Use the binary that matches the running Stork version (here **26.5.1**) and fetch it again after every Stork upgrade. Source for the pod method: https://docs.portworx.com/portworx-enterprise/operations/disaster-recovery/async-dr/prepare-px-cluster

**Method A: extract from the image on the connected VM** (no cluster access needed). The Stork image is already in your list (section 4.1, row 4), so you pulled it for the mirror:

```bash
docker pull --platform linux/amd64 docker.io/openstorage/stork:26.5.1
docker create --name stork-extract docker.io/openstorage/stork:26.5.1
docker cp stork-extract:/storkctl/linux/storkctl ./storkctl
docker rm stork-extract
sha256sum storkctl > storkctl.sha256
```

Copy `storkctl` and `storkctl.sha256` into the air gap, then on the air-gapped VM:

```bash
sha256sum -c storkctl.sha256
sudo install -m 0755 storkctl /usr/local/bin/storkctl
storkctl version
```

Expected: `storkctl Version: 26.5.1-<build>`. (`storkctl version` has no `--client` flag; it uses your kubeconfig.) The file extracted from the image is byte-identical to the one in the running pod.

**Method B: copy from the running Stork pod on the air-gapped VM** (needs cluster access; this is the documented method):

```bash
STORK_POD=$(oc get pods -n portworx -l name=stork -o jsonpath='{.items[0].metadata.name}')
oc cp -n portworx "$STORK_POD":/storkctl/linux/storkctl ./storkctl
sudo install -m 0755 ./storkctl /usr/local/bin/storkctl
storkctl version
```

Use `/storkctl/darwin/storkctl` for macOS admin machines. `storkctl` reads the same kubeconfig as `oc`.

---

## 10. Create and test a volume

Use a dedicated namespace. Use an image from your own registry for the test pod (the cluster has no internet). Here the mirrored `nginx-unprivileged` image is used because it contains a shell.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: px-repl2
provisioner: pxd.portworx.com
parameters:
  repl: "2"
allowVolumeExpansion: true
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: px-test-pvc
  namespace: px-test
spec:
  storageClassName: px-repl2
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 5Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: px-test-writer
  namespace: px-test
spec:
  securityContext:
    runAsNonRoot: true
    seccompProfile: {type: RuntimeDefault}
  containers:
  - name: w
    image: <MIRROR>/nginx-unprivileged:alpine-slim
    command: ["sh","-c","echo px-test-ok > /data/probe.txt && cat /data/probe.txt && sleep 3600"]
    securityContext: {allowPrivilegeEscalation: false, capabilities: {drop: [ALL]}}
    resources: {requests: {cpu: 50m, memory: 64Mi}, limits: {cpu: 200m, memory: 128Mi}}
    volumeMounts: [{name: d, mountPath: /data}]
  volumes: [{name: d, persistentVolumeClaim: {claimName: px-test-pvc}}]
```

Save the three objects above as `px-test.yaml`, then:

```bash
oc create namespace px-test
oc apply -f px-test.yaml --dry-run=server
oc apply -f px-test.yaml
oc -n px-test get pvc,pod
oc -n px-test logs px-test-writer
```

Expected: PVC `Bound`, pod `Running`, log `px-test-ok`.

Confirm replication inside Portworx:

```bash
oc exec <px-cluster-pod> -n portworx -c portworx -- /opt/pwx/bin/pxctl volume list
oc exec <px-cluster-pod> -n portworx -c portworx -- /opt/pwx/bin/pxctl volume inspect <pv-name>
```

Expected: `HA 2`, `Status up`, replica sets on two nodes, state `Attached`.

Remove the test objects when done (this deletes the test volume and its data): `oc delete namespace px-test` then `oc delete storageclass px-repl2`.

---

## 11. Troubleshooting

| Symptom | Cause | Action |
|---|---|---|
| `ImagePullBackOff` / `ErrImagePull` on any Portworx pod | Image missing in the mirror, wrong tag, wrong path, or no permission | `oc -n portworx describe pod <pod>` shows the exact image. Compare with the table in 4.1: the path is `<MIRROR>/<name>:<tag>`. Check the pull secret and the nodes' trust in the registry CA |
| `px-cluster-*` stuck in `ContainerCreating`, event `secret "internal-kvdb-tls-secret" not found` | cert-manager still starting | Wait (up to about 10 minutes). Check `oc -n portworx get issuer,certificate,certificaterequest` and the `cert-manager-*` pods. Escalate if the certificates are not `READY=True` after 15 minutes |
| `portworx-api`, `px-csi-ext`, `px-cache-agent` in `CrashLoopBackOff` | Portworx not up yet (their logs show gRPC connection errors to `portworx-api:9020`) | Expected until the `px-cluster-*` pods are ready; they recover on the next restart. If it persists after the cluster is `Running`, collect `oc -n portworx logs <pod> --previous` |
| StorageCluster stays `Initializing`; px-cluster pod logs mention devices | Disk missing, has a filesystem/partition, or has a different name on a node | Re-run the checks in 2.2 on that node. Do not format a disk unless you are certain it is unused |
| A node shows `Yes` but not `Yes(PX-StoreV2)` | Pre-flight check failed on at least one node; Portworx fell back to PX-StoreV1 | Verify metadata device size and that the device is empty on every node. A fallback cannot be fixed by waiting |
| Docker error `failed to read config content: NotFound` while tagging or pushing | Docker 29 containerd image store exported incomplete images (section 4.2) | Switch Docker to the classic store, pull and save again |
| An OpenShift ClusterOperator you did not touch is `Degraded` | Usually unrelated to Portworx | Check whether it was already degraded before the installation (`oc get co`) |

General diagnostics (read-only):

```bash
oc -n portworx get events --sort-by=.lastTimestamp | tail -30
oc -n portworx describe storagecluster
oc -n portworx logs deployment/portworx-operator --tail=100
oc -n portworx logs <px-cluster-pod> -c portworx --tail=100
```

---

## 12. Sources

- Install on bare metal OpenShift, air-gapped: https://docs.portworx.com/portworx-enterprise/platform/install/bare-metal/openshift-airgap
- Air-gapped Kubernetes install (single vs. multiple registries): https://docs.portworx.com/portworx-enterprise/platform/install/bare-metal/kubernetes-airgap
- Air-gapped OpenShift on vSphere (operator manifest with `reg=`): https://docs.portworx.com/portworx-enterprise/platform/install/vsphere/ocp-vsphere-airgap
- Prerequisites and ports: https://docs.portworx.com/portworx-enterprise/platform/prerequisites
- Supported Kubernetes/OpenShift versions: https://docs.portworx.com/portworx-enterprise/support-matrix/supported-kubernetes-versions
- Supported kernels: https://docs.portworx.com/portworx-enterprise/support-matrix/supported-kernels
- NFS ports: https://docs.portworx.com/portworx-enterprise/provision-storage/create-pvcs/open-nfs-ports
- Release notes: https://docs.portworx.com/portworx-enterprise/release-notes and operator release notes https://docs.portworx.com/portworx-enterprise/operator-release-notes
- Internal KVDB (StoreV2 uses the metadata drive, `px/metadata-node` label): https://docs.portworx.com/portworx-enterprise/concepts/kvdb-for-portworx/internal-kvdb
- Network data interface and bonding: https://docs.portworx.com/portworx-enterprise/operations/tune-performance
- `pxfslib` update and OpenShift upgrades: https://docs.portworx.com/portworx-enterprise/how-to-guides/pxlibupdate and https://docs.portworx.com/portworx-enterprise/platform/upgrade/upgrade-ocp
- PX CLI install: https://docs.portworx.com/px-cli/install-px-cli
- storkctl: https://docs.portworx.com/portworx-enterprise/operations/disaster-recovery/async-dr/prepare-px-cluster
- StorageCluster field reference (CRD): https://github.com/libopenstorage/operator/blob/master/deploy/crds/core_v1_storagecluster_crd.yaml
- Generated for 3.7.2.1: `https://install.portworx.com/3.7.2.1/images?kbver=<K8S_VERSION>`, `.../version?kbver=<K8S_VERSION>&opver=26.5.1`

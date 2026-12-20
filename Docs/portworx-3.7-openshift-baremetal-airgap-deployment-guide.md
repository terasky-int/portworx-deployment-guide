# Deploying Portworx Enterprise 3.7 on OpenShift (bare metal, local SSD, air-gapped)

| | |
|---|---|
| Portworx Enterprise | **3.7.2.1** (PX-StoreV2) |
| Portworx Operator | **26.5.1** |
| OpenShift | 4.18 – 4.22 (supported range for 3.7.2 per the Portworx support matrix) |
| Storage | Local SSD/NVMe disks in the worker nodes |
| Network | Air-gapped: the cluster pulls every image from your own registry |

**Audience:** DevOps engineers who know OpenShift and their own registry, but are new to Portworx.

**How to read the placeholders.** Values in `<ANGLE_BRACKETS>` are yours to fill in (section 3 lists them). Commands use `oc`. Run each command, compare with the "Expected" line, and only then continue.

**Validation status.** The install, verification, test-volume and removal steps (sections 4 to 10 and 13) were run on a test cluster, twice (OpenShift 4.18, Kubernetes 1.31.8, three worker nodes with virtual NVMe disks, registry reached through a project path). The upgrade section (12) was not run. Section 14 lists what was and was not tested. Your bare-metal hardware and registry may differ; treat anything not marked as tested with care.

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
12. [Upgrade](#12-upgrade)
13. [Remove Portworx (decommission)](#13-remove-portworx-decommission)
14. [What was tested](#14-what-was-tested)
15. [Sources](#15-sources)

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
  In an air gap the `px-enterprise` image must contain precompiled modules for your node kernel: the nodes cannot download newer ones from `mirrors.portworx.com`, and Portworx fails to start on a newer kernel. Plan kernel and OpenShift updates with the `pxfslib` procedure in section 12.4. https://docs.portworx.com/portworx-enterprise/how-to-guides/pxlibupdate
- [ ] Per storage node (PX-StoreV2): **8 CPU cores and 8 GB RAM minimum** (16 / 16 recommended), kernel 4.20 or later, `/var` with 30 GB free, `/opt` with 20 GB free, swap disabled. https://docs.portworx.com/portworx-enterprise/platform/prerequisites
- [ ] **NTP**: all nodes synchronized. Time drift between nodes "can cause unexpected behavior". https://docs.portworx.com/portworx-enterprise/platform/prerequisites
- [ ] **Network**: 10 Gbps recommended, 1 Gbps minimum (prerequisites page). For the data interface Portworx recommends at least 10 Gb/s and latency below 5 ms. Portworx uses **one** data interface (`network.dataInterface`; `auto` picks the first routable interface). If a node has several NICs, give Portworx a **bonded** interface; for LACP bonds set the Linux bonding `xmit_hash_policy` to `layer3+4`, because the default `layer2` sends traffic between two hosts over a single link. https://docs.portworx.com/portworx-enterprise/operations/tune-performance
- [ ] Free space for images on every node: the `px-enterprise` image alone is about **1.9 GB**.
- [ ] `cert-manager` is **not** already installed (Portworx deploys its own). If your cluster already has one, generate the StorageCluster with *Deploy Cert-Manager* cleared (section 5.3); that case was not tested. Check: `oc get crd | grep -i cert-manager`.
- [ ] Only one Prometheus Operator per cluster if you later choose Portworx-managed monitoring. This guide uses OpenShift's own monitoring (section 6.4).

### 2.2 Disks

Each storage node needs **two** unused block devices (more are allowed):

| Device | Minimum | Purpose |
|---|---|---|
| Data disk | 8 GB (128 GB recommended) | Storage pool |
| Metadata disk | **64 GB** and at least **450 IOPS** (150 GB if the disk's IOPS depend on its size) | PX-StoreV2 metadata **and the internal KVDB data** |

The disks must be blank: no partitions, no filesystem, not mounted, **not the OS disk**. Use the **same device names on every node** (for example `/dev/nvme0n1` and `/dev/nvme0n2`), because one StorageCluster spec covers all nodes.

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

**Only two entries depend on your cluster:** `kube-scheduler-amd64` and `kube-controller-manager-amd64` use your `<K8S_VERSION>`. All other entries are the same for every Kubernetes version (we compared the lists for 1.31.8 and 1.33.0).

| # | Source image (pull from) | Target (push to) | Role | Seen running in test |
|--:|---|---|---|:--:|
| 1 | `docker.io/portworx/px-enterprise:3.7.2.1` | `<MIRROR>/px-enterprise:3.7.2.1` | Portworx runtime, pulled onto each node by oci-monitor | yes |
| 2 | `docker.io/portworx/oci-monitor:3.7.2.1` | `<MIRROR>/oci-monitor:3.7.2.1` | Portworx node pod: installs and starts Portworx | yes |
| 3 | `docker.io/portworx/px-operator:26.5.1` | `<MIRROR>/px-operator:26.5.1` | Portworx Operator | yes |
| 4 | `docker.io/openstorage/stork:26.5.1` | `<MIRROR>/stork:26.5.1` | Stork scheduler extension | yes |
| 5 | `docker.io/openstorage/cmdexecutor:26.5.1` | `<MIRROR>/cmdexecutor:26.5.1` | Stork component | no |
| 6 | `docker.io/portworx/autopilot:1.6.1` | `<MIRROR>/autopilot:1.6.1` | Autopilot (optional feature) | no |
| 7 | `docker.io/portworx/cluster-diags:3.7.2` | `<MIRROR>/cluster-diags:3.7.2` | Diagnostics collection | no |
| 8 | `docker.io/portworx/px-cache-agent:1.2.1` | `<MIRROR>/px-cache-agent:1.2.1` | Portworx cache agent | yes |
| 9 | `docker.io/portworx/px-lib:pxfslibs-3.7.2.1-mver12-update` | `<MIRROR>/px-lib:pxfslibs-3.7.2.1-mver12-update` | `pxfslib` update for OpenShift upgrades | no |
| 10 | `docker.io/portworx/px-integration-operator:1.1.2-ea` | `<MIRROR>/px-integration-operator:1.1.2-ea` | Integration operator | no |
| 11 | `docker.io/portworx/px-fusion:1.1.2-ea` | `<MIRROR>/px-fusion:1.1.2-ea` | Fusion controller | no |
| 12 | `docker.io/portworx/portworx-dynamic-plugin:2.4.2` | `<MIRROR>/portworx-dynamic-plugin:2.4.2` | OpenShift console plugin | no |
| 13 | `docker.io/nginx/nginx-unprivileged:alpine-slim` | `<MIRROR>/nginx-unprivileged:alpine-slim` | Console plugin proxy | no |
| 14 | `docker.io/portworx/ccm-go:1.4.82` | `<MIRROR>/ccm-go:1.4.82` | Telemetry | no |
| 15 | `docker.io/portworx/realtime-metrics:1.0.41` | `<MIRROR>/realtime-metrics:1.0.41` | Telemetry | no |
| 16 | `docker.io/portworx/edge-envoy:2.0.156` | `<MIRROR>/edge-envoy:2.0.156` | Telemetry proxy | no |
| 17 | `docker.io/portworx/log-upload:1.1.181` | `<MIRROR>/log-upload:1.1.181` | Log uploader | no |
| 18 | `docker.io/portworx/px-pure-csi-driver:26.3.1` | `<MIRROR>/px-pure-csi-driver:26.3.1` | CSI | no |
| 19 | `docker.io/portworx/px-pure-csi-migrator:26.3.1` | `<MIRROR>/px-pure-csi-migrator:26.3.1` | CSI | no |
| 20 | `docker.io/portworx/px-pure-csi-attacher:26.3.1` | `<MIRROR>/px-pure-csi-attacher:26.3.1` | CSI | no |
| 21 | `docker.io/portworx/px-pure-csi-telemetry:26.3.1` | `<MIRROR>/px-pure-csi-telemetry:26.3.1` | CSI | no |
| 22 | `registry.k8s.io/sig-storage/livenessprobe:v2.20.0` | `<MIRROR>/livenessprobe:v2.20.0` | CSI sidecar | no |
| 23 | `registry.k8s.io/sig-storage/csi-node-driver-registrar:v2.18.0` | `<MIRROR>/csi-node-driver-registrar:v2.18.0` | CSI sidecar | yes |
| 24 | `registry.k8s.io/sig-storage/csi-provisioner:v6.4.0` | `<MIRROR>/csi-provisioner:v6.4.0` | CSI sidecar | yes |
| 25 | `registry.k8s.io/sig-storage/csi-resizer:v2.3.0` | `<MIRROR>/csi-resizer:v2.3.0` | CSI sidecar | yes |
| 26 | `registry.k8s.io/sig-storage/csi-snapshotter:v8.7.0` | `<MIRROR>/csi-snapshotter:v8.7.0` | CSI sidecar | yes |
| 27 | `registry.k8s.io/sig-storage/snapshot-controller:v8.7.0` | `<MIRROR>/snapshot-controller:v8.7.0` | CSI snapshot controller | no |
| 28 | `quay.io/prometheus/prometheus:v3.15.1` | `<MIRROR>/prometheus:v3.15.1` | Portworx-managed monitoring | no |
| 29 | `quay.io/prometheus-operator/prometheus-operator:v0.94.2` | `<MIRROR>/prometheus-operator:v0.94.2` | Portworx-managed monitoring | no |
| 30 | `quay.io/prometheus-operator/prometheus-config-reloader:v0.94.2` | `<MIRROR>/prometheus-config-reloader:v0.94.2` | Portworx-managed monitoring | no |
| 31 | `quay.io/prometheus/alertmanager:v0.34.2` | `<MIRROR>/alertmanager:v0.34.2` | Portworx-managed monitoring | no |
| 32 | `quay.io/jetstack/cert-manager-controller:v1.21.3` | `<MIRROR>/cert-manager-controller:v1.21.3` | cert-manager (KVDB TLS) | yes |
| 33 | `quay.io/jetstack/cert-manager-webhook:v1.21.3` | `<MIRROR>/cert-manager-webhook:v1.21.3` | cert-manager | yes |
| 34 | `quay.io/jetstack/cert-manager-cainjector:v1.21.3` | `<MIRROR>/cert-manager-cainjector:v1.21.3` | cert-manager | yes |
| 35 | `quay.io/jetstack/cert-manager-acmesolver:v1.21.3` | `<MIRROR>/cert-manager-acmesolver:v1.21.3` | cert-manager | no |
| 36 | `registry.k8s.io/kube-scheduler-amd64:v<K8S_VERSION>` | `<MIRROR>/kube-scheduler-amd64:v<K8S_VERSION>` | Stork scheduler | yes |
| 37 | `registry.k8s.io/kube-controller-manager-amd64:v<K8S_VERSION>` | `<MIRROR>/kube-controller-manager-amd64:v<K8S_VERSION>` | Kubernetes component listed by Portworx | no |
| 38 | `registry.k8s.io/pause:3.1` | `<MIRROR>/pause:3.1` | Pause container | yes |

"Seen running" means a container of that image was running (or, for #1, present on the nodes) in the test installation, which had telemetry off, OpenShift monitoring instead of Portworx-managed monitoring, and no Autopilot. Mirror the whole set anyway: it is what Portworx generates for air-gapped installs, and it means enabling a feature later does not need another transfer.

### 4.2 Pull, transfer, push

Use whatever tooling you normally use for registries. The tested method is Docker (commands below); Podman and tools such as `skopeo` can do the same, but were not tested.

**Important for Docker.** Docker 29 uses the containerd image store by default. In testing, `docker save` on that store exported **only the manifest** (about 10 KB, no layers) for the four `cert-manager-*` images, and a later `docker tag`/`push` failed with `failed to read config content: NotFound`. The archive looked normal, because the other 34 images were fine. Before you start, check `docker info -f '{{.DriverStatus}}'`. If it shows `io.containerd.snapshotter.v1`, switch to the classic store and restart Docker:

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

For 3.7.2.1 all three were present. If one is missing, add it in the same format as the other entries, with the upstream name and your Kubernetes version, for example `kubeScheduler: registry.k8s.io/kube-scheduler-amd64:v<K8S_VERSION>`, `kubeControllerManager: registry.k8s.io/kube-controller-manager-amd64:v<K8S_VERSION>`, `pause: registry.k8s.io/pause:3.1`; they are mirrored in section 4.1 (rows 36–38) and `customImageRegistry` redirects them.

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
| Security | Enable Authorization | Per your security policy (off in the test) |

Click **Finish**, give the spec a name, **Download .yaml**. Then **check the downloaded file**; in testing Central wrote an image tag (`oci-monitor:3.7.2`) that was not in the mirrored set (`3.7.2.1`):

```bash
grep -nE 'image:|customImageRegistry|imagePullSecret|imagePullPolicy|systemMetadataDevice|devices:|telemetry' -A1 storagecluster.yaml
```

Required results:

- `spec.image` is `docker.io/portworx/oci-monitor:3.7.2.1`. The tag must be `3.7.2.1`, matching your mirror. Correct the file if Central wrote another tag.
- `customImageRegistry: <MIRROR>`, `imagePullSecret: <PULL_SECRET>`, `imagePullPolicy: IfNotPresent`.
- `devices` lists `<DATA_DEVICE>`, `systemMetadataDevice` is `<METADATA_DEVICE>`.
- Telemetry `enabled: false`.
- `spec.image` keeps the `docker.io/portworx/` prefix. That is intended: the operator and oci-monitor replace the registry with `customImageRegistry` (section 8.2 proves it).

**Option B: use this file.** These are the fields Central generated in the test with the inputs above. Replace the placeholders:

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

Expected: `secret/<PULL_SECRET> created`. Portworx pods use this secret through `imagePullSecret` in the StorageCluster. The operator Deployment itself does not: if your registry requires authentication, also run `oc -n portworx secrets link portworx-operator <PULL_SECRET> --for=pull` after step 7.1 (the ServiceAccount is created by `px-operator.yaml`) and restart the operator pod if it is already in `ImagePullBackOff`. The link command was run in the test and the secret appeared in the ServiceAccount's `imagePullSecrets`, but the test registry allowed anonymous pulls, so pulling the operator image with authentication was not proven.

If the registry certificate is signed by an internal CA, the OpenShift nodes must trust it (`image.config.openshift.io/cluster`, `additionalTrustedCA`). Not tested.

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

Expected (about a minute): `prometheus-operator`, `prometheus-user-workload-0/1` and `thanos-ruler-user-workload-0/1` Running.

### 6.5 If you plan to use sharedv4 (RWX) volumes

NFS client packages and ports must be available on all workers first (Portworx documents an `px-repo` helper image for air gaps). This was not tested here; follow https://docs.portworx.com/portworx-enterprise/platform/install/bare-metal/openshift-airgap before creating the StorageCluster.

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

Expected: `storagecluster.core.libopenstorage.org/<name> created`.

### 7.4 Wait

```bash
oc -n portworx get storagecluster
oc -n portworx get storagenodes
oc -n portworx get pods -o wide
```

What to expect (timings from the test, with all images already in the mirror):

| Time | State |
|---|---|
| 0–1 min | StorageCluster `Initializing`. Stork and Stork-scheduler pods start, then `cert-manager-*` pods |
| 1–10 min | `px-cluster-*` pods stay in `ContainerCreating` with the event `MountVolume.SetUp failed for volume "kvdbcerts": secret "internal-kvdb-tls-secret" not found`. cert-manager events show `ErrInitIssuer ... internal-kvdb-ca-secret not found`. **This is normal while cert-manager finishes starting**: in the test it took about 9 minutes, then the certificates were issued and the pods continued. Do not delete anything |
| ~10–13 min | `px-cluster-*` pods pull `px-enterprise` (1.9 GB) and start. StorageCluster `Running`, StorageNodes `Online` |
| ~13–20 min | `portworx-api-*`, `px-csi-ext-*` and `px-cache-agent-*` show `CrashLoopBackOff` until Portworx itself is up; they then recover on their next automatic restart (Kubernetes restart back-off grows up to 5 minutes). `portworx-kvdb-*` pods appear |

**Timing varies.** The table is from a first install on nodes with empty image caches. In a second test on the same nodes (images already cached, certificates issued quickly) the StorageCluster showed `Degraded` for the first minute or so, then `Initializing`, and was `Running` after about 3.5 minutes. The `internal-kvdb-tls-secret not found` wait did not occur, `portworx-api`, `px-csi-ext` and `px-cache-agent` still crash-looped briefly (all ready after about 8 minutes, up to 9 restarts), and the Portworx alerts list kept three `NodeStateChange ... not in quorum` entries from the first minutes. Judge progress by the pod and StorageNode states, not by the clock.

Wait until every pod in the namespace is `Running` and fully ready before continuing. If you cleared *Deploy Cert-Manager* because your cluster already runs cert-manager, this path was not tested; the cert-manager waiting step above does not apply to Portworx-deployed cert-manager.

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

Image references of the pods (this check is not from the Portworx docs):

```bash
oc -n portworx get pods -o jsonpath='{range .items[*]}{range .spec.containers[*]}{.image}{"\n"}{end}{range .spec.initContainers[*]}{.image}{"\n"}{end}{end}' | sort -u | grep -v '^<MIRROR>/' || echo "all images from the mirror"
```

Expected: `all images from the mirror`. The `px-enterprise` image is pulled by oci-monitor onto each node; confirm it too:

```bash
oc -n portworx logs <px-cluster-pod> -c portworx | grep -E 'installing PX-OCI|Pulling image'
oc debug node/<node> -q -- chroot /host crictl images | grep px-enterprise
```

Expected: `installing PX-OCI from <MIRROR>/px-enterprise:3.7.2.1` and the image listed with your registry path. The `Pulling image <MIRROR>/px-enterprise:3.7.2.1` line appears only when the node does not already have the image (on a reinstall with a cached image it is absent).

Any image under `docker.io/portworx`, `docker.io/openstorage`, `registry.k8s.io` or `quay.io` is a configuration error: it would fail in an air gap.

### 8.3 Portworx status

```bash
oc -n portworx get pods -o wide | grep px-cluster
oc exec <px-cluster-pod> -n portworx -c portworx -- /opt/pwx/bin/pxctl status
oc exec <px-cluster-pod> -n portworx -c portworx -- /opt/pwx/bin/pxctl service pool show
oc exec <px-cluster-pod> -n portworx -c portworx -- /opt/pwx/bin/pxctl cluster provision-status
```

Expected in `pxctl status` (test values; sizes depend on your disks):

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
- In the test, 100 GiB data disks gave 86 GiB usable per node. The disks were virtual NVMe and reported as `STORAGE_MEDIUM_NVME`.
- The license on a new cluster is a trial (31 days in the test). Contact Portworx about production licensing.

### 8.4 Monitoring objects

```bash
oc -n portworx get servicemonitor,prometheusrule
```

Expected: ServiceMonitors `portworx`, `portworx-operator-metrics`, `px-cache-agent`, `stork`, and PrometheusRules `portworx` and `px-cache-agent-rules` (the latter appears a few minutes later). A further rule, `px-cache-agent-top-consumer-rules`, is created in namespace `openshift-monitoring`.

### 8.5 OpenShift console

With the operator installed from the manifest, no Portworx console plugin was registered in the test (`oc get consoleplugin` listed only OpenShift's own). The Portworx console dashboard is therefore not available in this setup; use `pxctl` and the monitoring objects. Ask Portworx support if you need the console plugin in an air gap.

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

Then `pxctl status`, `pxctl service pool show`, `pxctl volume list`, `pxctl --version` work as in the examples. The function uses the first `px-cluster` pod it finds; any node pod gives the same cluster-wide answer. Tested: `pxctl status` and `pxctl volume list` returned the expected output, and `pxctl --version` printed `3.7.2.1-e403c66 (OCI)`.

### 9.2 Standalone PX CLI (optional)

Documented at https://docs.portworx.com/px-cli/install-px-cli. It needs Portworx Enterprise 3.3 or later (this guide installs 3.7.2.1) and a valid kubeconfig that can reach the cluster. It is **not** distributed on a public URL: you must sign in to Portworx Central, so this step cannot be scripted and was **not tested** here (no Central login in the test setup).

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

Both are the docs' own examples, and the docs state the CLI behaves identically as a standalone binary (`px`) and as a `kubectl` plugin (`kubectl px`). Whether the CLI needs any internet access at run time is **not documented**; test it on the air-gapped VM before relying on it, and keep using `oc exec ... pxctl` (9.1) as the fallback.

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

Expected: `storkctl Version: 26.5.1-<build>`. (`storkctl version` has no `--client` flag; it uses your kubeconfig.) Tested: the file extracted from the image is byte-identical to the one in the running pod (same SHA-256).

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
| `px-cluster-*` stuck in `ContainerCreating`, event `secret "internal-kvdb-tls-secret" not found` | cert-manager still starting | Wait (up to about 10 minutes in the test). Check `oc -n portworx get issuer,certificate,certificaterequest` and the `cert-manager-*` pods. Escalate if the certificates are not `READY=True` after 15 minutes |
| `portworx-api`, `px-csi-ext`, `px-cache-agent` in `CrashLoopBackOff` | Portworx not up yet (their logs show gRPC connection errors to `portworx-api:9020`) | Expected until the `px-cluster-*` pods are ready; they recover on the next restart. If it persists after the cluster is `Running`, collect `oc -n portworx logs <pod> --previous` |
| StorageCluster stays `Initializing`; px-cluster pod logs mention devices | Disk missing, has a filesystem/partition, or has a different name on a node | Re-run the checks in 2.2 on that node. Do not format a disk unless you are certain it is unused |
| A node shows `Yes` but not `Yes(PX-StoreV2)` | Pre-flight check failed on at least one node; Portworx fell back to PX-StoreV1 | Verify metadata device size and that the device is empty on every node. A fallback cannot be fixed by waiting |
| Docker error `failed to read config content: NotFound` while tagging or pushing | Docker 29 containerd image store exported incomplete images (section 4.2) | Switch Docker to the classic store, pull and save again |
| An OpenShift ClusterOperator you did not touch is `Degraded` | Unrelated to Portworx | In the test, `control-plane-machine-set` was already degraded ("3 unmanaged node(s)") before the install |

General diagnostics (read-only):

```bash
oc -n portworx get events --sort-by=.lastTimestamp | tail -30
oc -n portworx describe storagecluster
oc -n portworx logs deployment/portworx-operator --tail=100
oc -n portworx logs <px-cluster-pod> -c portworx --tail=100
```

---

## 12. Upgrade

> **Not tested in our environment.** The steps below follow the Portworx 3.7 upgrade pages (listed in section 15); only the registry path differs, to match the layout used in this guide. Rehearse on a non-production cluster first.

### 12.1 Plan

- **Cadence.** Portworx recommends upgrading about every six months to the latest feature release line, then applying maintenance releases of that line as they are published. Portworx supports the latest release line, the two previous feature release lines, and up to two extended-maintenance lines. https://docs.portworx.com/portworx-enterprise/support/support-policy
- **Read the release notes** of the target version and check the support matrix for your OpenShift version: https://docs.portworx.com/portworx-enterprise/release-notes
- **Healthy cluster first:** StorageCluster `Running`, all StorageNodes `Online`, `pxctl status` operational (sections 8.1 and 8.3).
- **Operator first.** The Portworx cluster must be running the latest available Portworx Operator before you upgrade the StorageCluster. Operators 26.5.0 and later also block deleting a StorageCluster that has no `deleteStrategy` (see section 13).
- **Downtime.** "There will be downtime for applications using volumes with a replication factor of 1." Use replication factor 2 or 3 for volumes that must survive node restarts.
- **Cordoned nodes** are fine as long as their Portworx pods are still running.
- **Pre-stage the images.** In an air gap you must mirror the new images before upgrading Portworx or Kubernetes; otherwise "your pods can enter crash loops and cause service disruptions".

### 12.2 Mirror the new images

Repeat section 4 for the new version with the **same registry and the same `<MIRROR>` path** you used for the install. Download the new list from `https://install.portworx.com/<NEW_PORTWORX_VERSION>/images?kbver=<K8S_VERSION>`, compare it with section 4.1 (tags change between versions, and the two Kubernetes images follow your Kubernetes version), and mirror every entry that is new or changed. To see the registry path currently in use:

```bash
oc -n portworx get storagecluster -o jsonpath='{.items[0].spec.image}{"\n"}'
```

### 12.3 Upgrade steps

1. **Version manifest.** On the connected host download the manifest for the new versions and carry it into the air gap (check the three Kubernetes entries as in section 5.1):

   ```bash
   curl -o versions.yaml "https://install.portworx.com/<NEW_PORTWORX_VERSION>/version?kbver=<K8S_VERSION>&opver=<NEW_OPERATOR_VERSION>"
   ```

   Update the ConfigMap (the Portworx upgrade page deletes and recreates it):

   ```bash
   oc -n portworx delete configmap px-versions
   oc -n portworx create configmap px-versions --from-file=versions.yaml
   ```

   If you skip this, "you might not see the expected image versions".

2. **Operator.** Show the current image, edit the Deployment, and set the image to the **mirrored** new operator (`<MIRROR>/px-operator:<NEW_OPERATOR_VERSION>`, from the image list of the new version):

   ```bash
   oc -n portworx get deployment portworx-operator -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
   oc -n portworx edit deployment portworx-operator
   oc -n portworx rollout status deployment/portworx-operator
   ```

   The container is named `portworx-operator`. If your operator uses restricted RBAC, the Portworx page uses a regenerated manifest instead (`...?comp=pxoperator&kbver=<K8S_VERSION>&ns=<NAMESPACE>&rdpr=true`, with `reg=<MIRROR>` added for the mirror; that combination is untested): https://docs.portworx.com/portworx-enterprise/platform/upgrade/upgrade-operator

3. **StorageCluster.** Find its name, then edit it:

   ```bash
   oc -n portworx get storagecluster
   oc -n portworx edit storagecluster <storagecluster-name>
   ```

   - Change the tag in `spec.image` to the new version and keep the same prefix as today, e.g. `docker.io/portworx/oci-monitor:<NEW_PORTWORX_VERSION>`.
   - If `spec.stork.image` or `spec.autopilot.image` are set explicitly, update them to the versions in the new image list.
   - Optional **smart upgrade** (Portworx 3.1.2+ and Operator 24.2.0+): upgrade several nodes in parallel while keeping volume quorum. It is off by default (one node at a time, `maxUnavailable: 1`). Not supported with synchronous DR or KubeVirt VMs.

     ```yaml
     spec:
       updateStrategy:
         type: RollingUpdate
         rollingUpdate:
           maxUnavailable: 2        # nodes upgraded at a time
           disruption:
             allow: false
     ```

     Prerequisites: no nodes or pools in maintenance, no decommissioned nodes in `oc get storagenodes`, no node labelled `px/service=stop` or `px/service=disabled`.

   Portworx pods are deleted and recreated node by node. Pod deletion events are expected.

4. **Verify.**

   ```bash
   oc -n portworx get storagenodes -l name=portworx
   oc -n portworx get pods
   oc exec <px-cluster-pod> -n portworx -c portworx -- /opt/pwx/bin/pxctl status
   ```

   Every node must show the new version and `Online`, and all pods ready.

5. **If components keep old images.** In an air gap, "if you do not see the expected image versions that you have configured in the configmap", add `autoUpdateComponents: Once` to the StorageCluster. This makes the Operator reconcile all components and fetch the correct images. The Portworx page gives no field path; in the StorageCluster CRD it is `spec.autoUpdateComponents` (check with `oc explain storagecluster.spec.autoUpdateComponents`).

### 12.4 Before upgrading OpenShift or the node kernel (`pxfslib`)

The `px-enterprise` image carries precompiled kernel modules only for kernels that existed when it was released. In an air gap the nodes cannot download newer modules from `mirrors.portworx.com`, so on a newer kernel "Portworx will fail to come up" (nodes can show `StorageDown`). Before **every OpenShift upgrade**, and before OS kernel updates that need a node reboot, **even if you are not upgrading Portworx**, run the `pxfslib` update at least once. Source: https://docs.portworx.com/portworx-enterprise/how-to-guides/pxlibupdate and https://docs.portworx.com/portworx-enterprise/platform/upgrade/upgrade-ocp

The Portworx-recommended method for air gaps is operator-managed:

1. Get the image name for your Portworx version, mirror it (it is row 9 of section 4.1 for 3.7.2.1), and note the path you pushed it to:

   ```bash
   curl -fsL "https://install.portworx.com/<PORTWORX_VERSION>/?comp=pxlibupdate" | grep image: | sed 's/image://'
   ```

2. Add this to the StorageCluster, then apply it:

   ```yaml
   spec:
     pxfslibsUpdate:
       enabled: true
       image: <MIRROR>/px-lib:pxfslibs-<PORTWORX_VERSION>-mver<xx>-update
       autoDelete: true
       onDemandTrigger: "<current date and time>"
   ```

   `onDemandTrigger` starts an update each time you change its timestamp; `schedule` (a cron expression) repeats it. Without either, the DaemonSet runs only during a Portworx install or upgrade. The Portworx page pushes the image keeping a `portworx/` sub-path; use the path you actually pushed to in `image`. The `spec.pxfslibsUpdate` field exists in the live CRD of the test cluster; the update itself was not run.

3. Check completion in the status: `oc -n portworx get storagecluster <storagecluster-name> -o yaml`.

If you move from OpenShift 4.11 or older to 4.12 or newer, the Portworx page also requires the `monitoring` block of the StorageCluster to use OpenShift's Prometheus; this guide already does (section 5.3).

---

## 13. Remove Portworx (decommission)

> **Destructive.** Only for a cluster you are decommissioning or rebuilding. Back up data first.

Source: https://docs.portworx.com/portworx-enterprise/platform/uninstall/uninstall-operator

1. Stop the applications, delete the Portworx PVCs, and wait until `oc get pv` and `oc get volumeattachment` show no Portworx volumes.
2. Add `spec.deleteStrategy.type: Uninstall` to the StorageCluster (`oc -n portworx edit storagecluster <name>`), then delete it:

   ```bash
   oc -n portworx delete storagecluster <name>
   ```

3. Delete the operator: `oc -n portworx delete deployment portworx-operator`.

Guardrails (Portworx 3.7 docs): if PVCs that use a Portworx StorageClass still exist, the uninstall is blocked until the Portworx volumes are removed (`spec.deleteStrategy.ignoreVolumes: true` bypasses this and risks stuck PVs; use it only on purpose). Operator 26.5.0 and later also block deleting a StorageCluster that has no `deleteStrategy`, and emit a `DeleteStrategyPreset` warning event if `deleteStrategy` is already set on a running StorageCluster, so set it only when you are ready to uninstall. https://docs.portworx.com/portworx-enterprise/platform/upgrade/upgrade-operator

The Portworx docs say `Uninstall` removes the Portworx objects, the Portworx service and `/etc/pwx`, `/opt/pwx` from the nodes, and that it does **not** format the data disks or delete the KVDB metadata. **In our test it left more behind than that** (OpenShift 4.18, after step 3 above):

- `/etc/pwx` (old `cluster_uuid`, license files, KVDB certificates) and `/var/lib/osd` were still on every node; `/opt/pwx` was empty.
- The device-mapper volumes `pwx0-*` and the md RAID `md127` (built on the data disk) were still active, the `px` kernel module was still loaded, and a tmpfs was still mounted on `/var/lib/osd/lttng`. While these are active, `wipefs` fails with `Device or resource busy`.
- The metadata disk still carried an xfs filesystem (label `mdvol`) and the data disk a RAID/LVM signature.

This guide does not use `UninstallAndWipe`, because the extra image it needs in an air gap is not documented. Erase the disks yourself under your data-destruction policy. If you want to reinstall on the same disks, this sequence worked in the test. Run it on **one node first**, check the result, then repeat on the others (it destroys all Portworx data on that node; check with `lsblk` first that `<DATA_DEVICE>` and `<METADATA_DEVICE>` are not the OS disk and that nothing else uses them):

```bash
oc debug node/<node> -- chroot /host sh -c '
  while grep -q /var/lib/osd/lttng /proc/mounts; do umount /var/lib/osd/lttng || break; done
  dmsetup ls                                   # names below are the ones seen in the test
  for d in pwx0-pxMetaFS pwx0-pxpool pwx0-pxpool-tpool pwx0-pxpool_tdata pwx0-pxpool_tmeta; do dmsetup remove $d; done
  mdadm --stop /dev/md127
  rmmod px
  wipefs -a <DATA_DEVICE> <METADATA_DEVICE>
  rm -rf /etc/pwx /opt/pwx /var/lib/osd'
```

Confirm per node with `oc debug node/<node> -- chroot /host wipefs -n <DATA_DEVICE> <METADATA_DEVICE>` (must print nothing) and `lsblk -f` (no FSTYPE; a stale label may show for a minute until udev refreshes). A node reboot also clears the module and mounts, but the disk signatures still have to be wiped.

The Portworx docs do **not** cover the other objects this guide created. If you are fully decommissioning, remove them yourself (housekeeping, not from the Portworx docs). In our test, after the StorageCluster was deleted, the operator had already removed cert-manager, its CRDs, the Portworx StorageClasses and the CSI driver object. These were still present and were deleted by hand:

| Object | Command |
|---|---|
| Operator Deployment | `oc -n portworx delete deployment portworx-operator` (step 3 above) |
| Namespace `portworx` (ConfigMap `px-versions`, secret `<PULL_SECRET>`, ServiceAccounts, everything else in it) | `oc delete namespace portworx` |
| SCCs | `oc delete scc portworx portworx-preflight portworx-restricted` |
| Mutating webhook | `oc delete mutatingwebhookconfiguration portworx-operator-mutating-webhook` |
| ConfigMaps in `kube-system` (names contain your cluster name) | `oc -n kube-system get cm \| grep -E 'px-bootstrap\|px-cloud-drive\|stork'`, then delete those |
| PrometheusRule `px-cache-agent-top-consumer-rules` in `openshift-monitoring` | `oc -n openshift-monitoring delete prometheusrule px-cache-agent-top-consumer-rules` |
| ClusterRole / ClusterRoleBinding `portworx-operator` | `oc delete clusterrole,clusterrolebinding portworx-operator` |
| Portworx and Stork CRDs (about 45; deleting them deletes every Portworx custom resource) | `oc get crd -o name \| grep -E '(libopenstorage\.org\|portworx\.io\|portworx\.com)$'`, review the list, then delete |

Afterwards these must print nothing, otherwise a reinstall starts from a dirty state: `oc get crd | grep -iE 'libopenstorage|portworx|cert-manager|stork'`, `oc get clusterrole,clusterrolebinding,scc | grep -iE 'portworx|px-|stork|cert-manager'`.

Delete the namespace and the CRDs only **after** the StorageCluster is gone and the nodes are cleaned up, and never as a shortcut for the uninstall steps above. **Do not** run `oc delete -f px-operator.yaml`: it contains the `portworx` Namespace, so it deletes everything in it in one step, before the StorageCluster has been uninstalled properly.

---

## 14. What was tested

| Area | Result |
|---|---|
| Platform | OpenShift 4.18 (Kubernetes 1.31.8) on VMware VMs, three workers with 16 vCPU / 64 GB RAM, each with a 64 GB and a 100 GB virtual NVMe disk (blank). **Not bare metal.** |
| Registry | A public Docker Hub account used through a project path (`docker.io/<account>`), reached from the nodes. Images flattened as in section 4.1. Anonymous pulls were allowed, so the **authenticated pull path for the operator was not tested**; the pull secret was used by the Portworx pods |
| Image transfer | `docker pull`, `docker save`, removal of the local images, `docker load`, `docker tag`, `docker push` of all 38 images on Docker with the classic image store |
| Install | Operator from `px-operator.yaml`, StorageCluster as in 5.3, version ConfigMap and user-workload monitoring as in section 6. All pods ready about 20 minutes after creating the StorageCluster |
| CLIs | `pxctl` via `oc exec` and a shell wrapper; `storkctl` extracted from the Stork image and copied from the pod (identical binaries). The standalone PX CLI needs a Portworx Central login and was **not** tested |
| Remove and reinstall | Section 13 (`deleteStrategy: Uninstall`, delete the StorageCluster, then the operator) was run, followed by the node and cluster cleanup in that section. Sections 2 to 10 were then followed again from a clean state, using only the guide text (images already mirrored, files copied from the first run, StorageCluster from Option B): all checks in sections 8 and 10 and the `pxctl` and `storkctl` (method B) steps gave the expected results |
| Result | `PX is operational`; three storage nodes `Online`; PX-StoreV2 on all nodes; all pod images, and the node's `px-enterprise` image, from the mirror; ServiceMonitors and PrometheusRules created; a replicated (HA 2) volume was provisioned, attached and written to |

**Not tested** (verify in your environment):

- Real bare-metal hardware, SAN-backed or SATA SSD media types, bonded or dedicated data NICs, NTP checks.
- Everything in section 12 (upgrade, `pxfslib`, smart upgrade) and the `px/metadata-node` label (section 7.2): taken from the Portworx docs, not run.
- A cold start with empty node image caches was exercised only in the first install; the reinstall test (table above) reused cached images.
- A registry given as bare `host:port` without a project path. The Portworx script and operator documentation describe a different image layout for that case (`<registry>/portworx/<image>`); this guide uses the project-path layout because that is the one tested.
- Registry with an internal CA, or one that requires authentication for pulling the operator image.
- sharedv4 / NFS volumes, Portworx-managed monitoring, telemetry, Autopilot, the OpenShift console plugin, RBAC authorization.
- Portworx upgrade, OpenShift upgrade, and `UninstallAndWipe`.
- Clusters that already run cert-manager.

---

## 15. Sources

- Install on bare metal OpenShift, air-gapped: https://docs.portworx.com/portworx-enterprise/platform/install/bare-metal/openshift-airgap
- Air-gapped Kubernetes install (single vs. multiple registries): https://docs.portworx.com/portworx-enterprise/platform/install/bare-metal/kubernetes-airgap
- Air-gapped OpenShift on vSphere (operator manifest with `reg=`): https://docs.portworx.com/portworx-enterprise/platform/install/vsphere/ocp-vsphere-airgap
- Prerequisites and ports: https://docs.portworx.com/portworx-enterprise/platform/prerequisites
- Supported Kubernetes/OpenShift versions: https://docs.portworx.com/portworx-enterprise/support-matrix/supported-kubernetes-versions
- Supported kernels: https://docs.portworx.com/portworx-enterprise/support-matrix/supported-kernels
- NFS ports: https://docs.portworx.com/portworx-enterprise/provision-storage/create-pvcs/open-nfs-ports
- Operator upgrade (uses `ns=` and `kbver=`): https://docs.portworx.com/portworx-enterprise/platform/upgrade/upgrade-operator
- Uninstall: https://docs.portworx.com/portworx-enterprise/platform/uninstall/uninstall-operator
- Release notes: https://docs.portworx.com/portworx-enterprise/release-notes and operator release notes https://docs.portworx.com/portworx-enterprise/operator-release-notes
- Internal KVDB (StoreV2 uses the metadata drive, `px/metadata-node` label): https://docs.portworx.com/portworx-enterprise/concepts/kvdb-for-portworx/internal-kvdb
- Network data interface and bonding: https://docs.portworx.com/portworx-enterprise/operations/tune-performance
- Support policy and upgrade cadence: https://docs.portworx.com/portworx-enterprise/support/support-policy
- Upgrade: https://docs.portworx.com/portworx-enterprise/platform/upgrade/upgrade-px-operator , https://docs.portworx.com/portworx-enterprise/platform/upgrade/airgap-upgrade , https://docs.portworx.com/portworx-enterprise/platform/upgrade/upgrade-ocp
- `pxfslib` update: https://docs.portworx.com/portworx-enterprise/how-to-guides/pxlibupdate
- PX CLI install: https://docs.portworx.com/px-cli/install-px-cli
- storkctl: https://docs.portworx.com/portworx-enterprise/operations/disaster-recovery/async-dr/prepare-px-cluster
- StorageCluster field reference (CRD): https://github.com/libopenstorage/operator/blob/master/deploy/crds/core_v1_storagecluster_crd.yaml
- Generated for 3.7.2.1: `https://install.portworx.com/3.7.2.1/images?kbver=<K8S_VERSION>`, `.../version?kbver=<K8S_VERSION>&opver=26.5.1`

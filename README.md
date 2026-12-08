# Helm Charts

Each helm chart that you can use has the following keys and you need to set them. The `cluster.provider` is used as a key for the various cloud features enabled. Also you only need to specify one cloud provider, **not** both if deploying to cloud. As of writing this doc, AWS and Azure are fully supported.

```bash
# dict with what features and the env you're deploying to
cluster:
  provider: local  # choose from: local | aws | azure
  cloudNativeServices: false # set to true to use Cloud Native Services (SecretsManager and IAM for AWS; KeyVault & Managed Identities for Azure), synced via External Secrets Operator

aws:
  # the aws cli commands uses the name 'besu-sa' so only change this if you altered the name
  serviceAccountName: besu-sa
  # the region you are deploying to
  region: ap-southeast-2

azure:
  serviceAccountName: besu-sa
  # the clientId of the user assigned managed identity (used by workload identity for the hooks and the External Secrets SecretStore)
  identityClientId: azure-clientId
  keyvaultName: azure-keyvault
  # the tenant ID of the key vault
  tenantId: azure-tenantId
  # the subscription ID to use - this needs to be set explicitly when using multi tenancy
  subscriptionId: azure-subscriptionId

```

Setting the `cluster.cloudNativeServices: true` will:

- Keys are stored in KeyVault or Secrets Manager
- We make use of Managed Identities or IAMs for access
- Keys are synced into each node's `<fullname>-keys` Secret by [External Secrets Operator](https://external-secrets.io) (ESO), which must be installed on the cluster (see below)

You are encouraged to pull these charts apart and experiment with options to learn how things work.

## Cluster prerequisites: CSI drivers and External Secrets

The `besu-node` chart creates a StorageClass for each node, and, when `cloudNativeServices: true`, an ExternalSecret and SecretStore. **It does not install the drivers or operators behind them.** If they're missing, `helm install` fails with `no matches for kind "ExternalSecret"`, or it succeeds but the pod stays `Pending` / `ContainerCreating`. The PVC then shows `waiting for a volume to be created, either by external provisioner "<name>" or manually created`, or the pod reports `secret "<fullname>-keys" not found`. Install the drivers for your settings **once per cluster, before installing any besu-node release**.

### Which driver you need

| `cluster.provider` | Setting | Driver / provisioner | Installed by default? |
|---|---|---|---|
| `azure` | `storage.azure.diskType: azure-file` | `file.csi.azure.com` | Yes (AKS built-in) |
| `azure` | `premium-ssd-v1` / `premium-ssd-v2` / `ultra-disk` | `disk.csi.azure.com` | Yes (AKS built-in). Ultra Disk also needs `--enable-ultra-ssd` on the nodepool |
| `azure` | `local-nvme` | `localdisk.csi.acstor.io` (Azure Container Storage v2) | **No** |
| `aws` | `storage.aws.diskType: gp3` / `io2` | `ebs.csi.aws.com` (Amazon EBS CSI driver) | **No** |
| `aws` | `local-nvme` | none (static `hostPath` PV) | n/a. The instance store must be formatted and mounted on the node (see below) |
| `azure` / `aws` | `cluster.cloudNativeServices: true` | External Secrets Operator (`external-secrets.io/v1` CRDs) | **No** |
| `local` | — | none (static `hostPath` PV at `/tmp/<release>`) | n/a. For local development only; data does not survive a node reboot (see [Local Development](#local-development)) |

Check what's already installed:

```bash
kubectl get csidrivers
kubectl get crd externalsecrets.external-secrets.io   # External Secrets Operator
```

### Azure

**Local NVMe (`local-nvme`): Azure Container Storage v2.** The nodepool must use a VM size with local NVMe (e.g. Lsv3 / Lasv4) and a managed OS disk, so an ephemeral OS disk doesn't take one of the NVMe devices. You need Azure CLI 2.83.0 or later.

```bash
az extension add --upgrade --name k8s-extension
az aks update -n <cluster> -g <resource-group> --enable-azure-container-storage

# verify (the NVMe driver pods appear once the first besu-node StorageClass exists)
kubectl get deploy -n kube-system | grep acstor
kubectl get pod -n kube-system | grep acstor
```

If Azure Container Storage v1 is installed, remove it first. Data on local NVMe is node-local: it's lost if the node is deleted, reimaged or deallocated. See [Install Azure Container Storage](https://learn.microsoft.com/en-us/azure/storage/container-storage/install-container-storage-aks) and [Use with local NVMe](https://learn.microsoft.com/en-us/azure/storage/container-storage/use-container-storage-with-local-disk).

### AWS

**EBS volumes (`gp3` / `io2`): Amazon EBS CSI driver.** EKS doesn't install this driver by default. It needs an IAM role with `AmazonEBSCSIDriverPolicyV2`, and is best installed as the EKS add-on:

```bash
# IAM role for the driver's service account (requires an OIDC provider on the cluster)
eksctl create iamserviceaccount \
  --name ebs-csi-controller-sa --namespace kube-system --cluster <cluster> \
  --role-name AmazonEKS_EBS_CSI_DriverRole --role-only \
  --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicyV2 \
  --approve

aws eks create-addon --cluster-name <cluster> --addon-name aws-ebs-csi-driver \
  --service-account-role-arn arn:aws:iam::<account-id>:role/AmazonEKS_EBS_CSI_DriverRole

kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-ebs-csi-driver
```

> **EKS Auto Mode:** Auto Mode has its own built-in EBS provisioner, `ebs.csi.eks.amazonaws.com`, and doesn't use `ebs.csi.aws.com`. The chart's StorageClass uses `ebs.csi.aws.com`, so on an Auto Mode cluster you need either the add-on above or a StorageClass changed to the Auto Mode provisioner.

See [Use Kubernetes volume storage with Amazon EBS](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html).

**Local NVMe (`local-nvme`).** There's no driver to install. The chart creates a static `hostPath` PV at `storage.aws.nvmePath/<release>`, so the instance store (i3 / i3en / i4i etc.) must already be formatted and mounted at `storage.aws.nvmePath` when the node boots. On AL2023 EKS nodes you can have `nodeadm` do this by setting `spec.instance.localStorage.strategy` in the node's `NodeConfig` (`RAID0` stripes all instance-store disks; the default mount path is `/mnt/k8s-disks/`). Run `findmnt` on a node to confirm the path, then set `storage.aws.nvmePath` to match. Pin pods to that nodegroup with `affinity`, because the data lives on the node.

### External Secrets Operator (`cloudNativeServices: true`)

With `cloudNativeServices: true`, the pre-install hook (or the genesis job, for validators) writes each node's keys to Key Vault / Secrets Manager. The chart then creates an `ExternalSecret` that syncs three of them into the `<fullname>-keys` Secret the pod mounts at `/keys`:

| Vault secret | Key in `<fullname>-keys` |
|---|---|
| `<fullname>-nodekey` | `nodekey` |
| `<fullname>-nodekeypub` | `nodekey.pub` |
| `<fullname>-enode` | `enode` |

Anything else in the vault for that node is ignored. All three must exist, because ESO won't sync the Secret if any referenced key is missing.

**Install ESO** (once per cluster, provider-agnostic). Tested against chart `2.9.0`; if you manage it with Argo CD, use `chart: external-secrets`, `repoURL: https://charts.external-secrets.io`, `targetRevision: 2.9.0`:

```bash
helm repo add external-secrets https://charts.external-secrets.io
helm repo update
helm install external-secrets external-secrets/external-secrets \
  --version 2.9.0 \
  --namespace external-secrets --create-namespace --wait

kubectl get pods -n external-secrets
kubectl get crd externalsecrets.external-secrets.io
```

**Authentication.** By default the chart creates a namespaced `SecretStore` per release. It authenticates as the same service account the besu pods and hooks already use (`azure.serviceAccountName` / `aws.serviceAccountName`):

| Provider | SecretStore auth | Service account / identity requirements |
|---|---|---|
| Azure | `azurekv`, `authType: WorkloadIdentity`, vault `https://<azure.keyvaultName>.vault.azure.net` | AKS with `--enable-oidc-issuer --enable-workload-identity`. SA annotated `azure.workload.identity/client-id: <identityClientId>`, with a federated credential on that managed identity. The identity needs to read secrets (e.g. `Key Vault Secrets User`), plus write access for the hooks (e.g. `Key Vault Secrets Officer`) |
| AWS | `aws` / `SecretsManager` in `aws.region`, `auth.jwt.serviceAccountRef` (IRSA) | SA annotated `eks.amazonaws.com/role-arn: <role>`. The role needs `secretsmanager:GetSecretValue` and `secretsmanager:DescribeSecret`, plus create/delete for the hooks |

To use a store you already manage instead, for example a `ClusterSecretStore` that uses EKS Pod Identity or the ESO controller's own identity, point the chart at it:

```yaml
externalSecrets:
  secretStoreRef:
    name: my-cluster-store
    kind: ClusterSecretStore
```

**Verify** after installing a node:

```bash
kubectl get secretstore,externalsecret -n <namespace>     # STATUS Valid / SecretSynced
kubectl get secret <fullname>-keys -n <namespace>
kubectl describe externalsecret <fullname>-keys -n <namespace>   # auth / missing-key errors show here
```

### Emergency node key override (`node.besu.nodekey`)

`node.besu.nodekey` is a break-glass option for recovery, for example promoting a synced RPC node to a validator when the region running the validators is down. It isn't the normal way to set or change a node's keys. Set it to the private key in hex; besu derives the public key, enode and address from it at startup.

```bash
helm upgrade <release> ./charts/besu-node -f <values> --set node.besu.nodekey=<private-key-hex>
```

The chart stores the key in a `<fullname>-nodekey` Secret and points besu at it, and the pod restarts by itself. The node's own keys in `<fullname>-keys` are left untouched, so unsetting the value switches it back.

**What it doesn't update.** The pre-install hook normally keeps a node's keys, the `besu-peers` static nodes and the `<fullname>-address` ConfigMap in step, and with `cloudNativeServices: true` it writes the keys to Key Vault / Secrets Manager. The override bypasses all of that, so while it's set:

- Key Vault / Secrets Manager (and `<fullname>-keys`) still hold the node's original keys, not the ones it's running with.
- `besu-peers` still lists the node's original enode. The node still dials its own static peers, so it joins the network. If node permissioning is on, add the new enode to the allowlist.
- `<fullname>-address` still shows the original address.

Treat it as temporary. Once things are stable, either unset it, or move the role onto a node that owns those keys properly, e.g. a `besu-node-validator-<N>` release, whose hook reuses that validator's existing keys in the vault and adds its enode to `besu-peers`.

- **Never run two nodes with the same validator key.** Stop the original node (e.g. scale it to 0) before you switch, and switch back before you start it again.
- **The key ends up in Helm's release history.** Don't put it in a values file in source control. Read it from your vault at recovery time and pass it with `--set`, e.g. `--set node.besu.nodekey=$(aws secretsmanager get-secret-value --secret-id besu-node-validator-1-nodekey --query SecretString --output text)`, or the `az keyvault secret show ... --query value -o tsv` equivalent.

## Local Development:

These charts are built for cloud clusters (`azure` and `aws`). `cluster.provider: local` is for local development and testing only. Each node's data goes in a static `hostPath` PersistentVolume at `/tmp/<release>` on the Kubernetes node, not in a volume from the cluster's StorageClass. This is deliberate, to keep local setups simple. Treat the chain as disposable:

- **Data doesn't survive a reboot.** When the node reboots, or `/tmp` is cleaned, every node's data is gone. Many Linux distributions clear `/tmp` at boot, and on some (for example Ubuntu 25.10 and later) it's held in memory.
- **The loss is silent.** The pods come back, Helm reports the releases as healthy, and the network starts again from block 0 with the same genesis and keys. Check the block height if you're expecting an existing chain.

For data that has to last, use `azure` or `aws` storage.

Minikube defaults to 2 CPU's and 2GB of memory, unless configured otherwise. We recommend you starting with at least 16GB, depending on the amount of nodes you are spinning up - the recommended requirements for each besu node are 4GB

```bash
minikube start --memory 16384 --cpus 2
# or with RBAC
minikube start --memory 16384 --cpus 2 --extra-config=apiserver.Authorization.Mode=RBAC
# optionally start the dashboard
minikube dashboard &
```

Verify kubectl is connected to Minikube with: (please use the latest version of kubectl)

```bash
$ kubectl version
Client Version: v1.36.0
Kustomize Version: v5.8.1
Server Version: v1.35.1
```

## Usage

### _Spin up prometheus-stack for metrics: (Optional but recommended)_

**NOTE:** this uses charts from prometheus-community - please configure this as per your requirements and policies

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
# NOTE: please refer to values/monitoring.yml to configure the alerts per your requirements ie slack, email etc
helm install monitoring prometheus-community/kube-prometheus-stack --version 88.5.2 --namespace=monitoring --create-namespace --values ./values/monitoring.yml --wait
```

Locally you can open grafana on port 3000
```bash
kubectl port-forward -n monitoring $(kubectl get pod -n monitoring -l app.kubernetes.io/name=grafana -o name) 3000:3000
```
### _For Besu:_

The charts are published to a Helm repository on each release, so you can install them without cloning this repo:

```bash
helm repo add besu https://consensys-incorporated.github.io/besu-kubernetes
helm repo update
helm search repo besu
```

The commands below use the local `./charts/...` paths. To use the published charts instead, replace `./charts/besu-genesis` with `besu/besu-genesis` and `./charts/besu-node` with `besu/besu-node`, and add `--version <x.y.z>` to pin a release. The `--values` files under [values/](values/) live in this repo, so you'll still need copies of them.

```bash
# The following step creates config maps required for subsequent steps. Allow Kubernetes jobs to complete the process before proceeding to next steps. 
# It has been noted that genesis tool take a little time to complete. Wait for the pod to complete its work.
helm install genesis ./charts/besu-genesis --namespace besu --create-namespace --values ./values/genesis-predefined.yml
# Now that the genesis in created with keys, create the validators
helm install validator-1 ./charts/besu-node --namespace besu --values ./values/validator.yml
helm install validator-2 ./charts/besu-node --namespace besu --values ./values/validator.yml
helm install validator-3 ./charts/besu-node --namespace besu --values ./values/validator.yml
helm install validator-4 ./charts/besu-node --namespace besu --values ./values/validator.yml
# Now an RPC node
helm install rpc-1 ./charts/besu-node --namespace besu --values ./values/rpc.yml

# Logs when all 4 validators have not yet started
2024-09-12 05:05:47.566+00:00 | EthScheduler-Timer-0 | INFO  | FullSyncTargetManager | Unable to find sync target. Currently checking 3 peers for usefulness
2024-09-12 05:05:52.567+00:00 | EthScheduler-Timer-0 | INFO  | FullSyncTargetManager | Unable to find sync target. Currently checking 3 peers for usefulness
2024-09-12 05:05:57.045+00:00 | BftProcessorExecutor-QBFT-0 | INFO  | RoundChangeManager | BFT round summary (quorum = 3)
2024-09-12 05:05:57.045+00:00 | BftProcessorExecutor-QBFT-0 | INFO  | RoundChangeManager | Address: 0x4d27048b7f2bd1ca29d96a0c28e881179ee4d6bc  Round: 2 (Local node)
2024-09-12 05:05:57.046+00:00 | BftProcessorExecutor-QBFT-0 | INFO  | RoundChangeManager | Address: 0x5caaded557eaa2b403147a09debe48fa73477b72  Round: 2
2024

# Logs when all 4 validators started and connected
2024-09-12 05:12:04.715+00:00 | BftProcessorExecutor-QBFT-0 | INFO  | QbftRound | Importing proposed block to chain. round=ConsensusRoundIdentifier{Sequence=1, Round=4}, hash=0x916003b5f8468e09416c9d35d803225b56d693a1b6b88401c2262b3aa5588a8a
2024-09-12 05:12:04.732+00:00 | BftProcessorExecutor-QBFT-0 | INFO  | QbftBesuControllerBuilder | Imported #1 / 0 tx / 0 pending / 0 (0.0%) gas / (0x916003b5f8468e09416c9d35d803225b56d693a1b6b88401c2262b3aa5588a8a)
2024-09-12 05:12:06.101+00:00 | EthScheduler-Timer-0 | INFO  | FullSyncTargetManager | Unable to find sync target. Currently checking 5 peers for usefulness
2024-09-12 05:12:09.037+00:00 | BftProcessorExecutor-QBFT-0 | INFO  | QbftBesuControllerBuilder | Produced #2 / 0 tx / 0 pending / 0 (0.0%) gas / (0xb04b1dfeca0605fd4e2cb2bb91085d3dc14d0c89da9a5b238204892201c571a4)
2024-09-12 05:12:14.044+00:00 | BftProcessorExecutor-QBFT-0 | INFO  | QbftBesuControllerBuilder | Imported #3 / 0 tx / 0 pending / 0 (0.0%) gas / (0xb86626f296bdcf08d5e794cc8153d716ce0ac740a11109472655cff8abfe183a)
```

### _Exposing RPC outside the cluster:_

`besu-node` can create an Ingress (`node.ingress`) or a Gateway API HTTPRoute (`node.httpRoute`) for a node. Both are off by default, and you can enable one or the other, not both. Ingress is the common choice today, but the Gateway API is where Kubernetes is moving. They route `/` to JSON-RPC when `node.besu.rpc.enabled` is true, and `/ws` to WebSocket when `node.besu.ws.enabled` is true. The values follow the usual Helm chart layout:

```yaml
node:
  ingress:
    enabled: true
    className: traefik
    annotations:
      cert-manager.io/cluster-issuer: letsencrypt   # cert-manager issues the TLS secret below
    hosts: ["rpc-1.example.com"]
    tls:
      - secretName: rpc-1-tls
        hosts: ["rpc-1.example.com"]
  # or, with the Gateway API CRDs and a Gateway installed:
  httpRoute:
    enabled: true
    parentRefs:
      - name: gateway
        namespace: gateway-system
        sectionName: https
    hostnames: ["rpc-1.example.com"]
```

Before you turn either on:

- **Expose RPC nodes only.** Don't expose validators or bootnodes.
- **Lock down the API.** By default RPC has no authentication (`node.besu.rpc.authenticationEnabled: false`) and `node.besu.rpc.api` includes `ADMIN`, `DEBUG` and `PERM`. Turn authentication on, cut the API list down to what clients need (for example `["ETH","NET","WEB3"]`), or both.
- **Use a controller that routes to pods.** The node Service is headless (`node.service.headless: true`), so the Ingress or Gateway has to send traffic straight to the pod. Traefik, ingress-nginx, Envoy Gateway and the AWS Load Balancer Controller with `alb.ingress.kubernetes.io/target-type: ip` do this. Controllers that need a NodePort Service, such as the AWS controller's `instance` target type, won't work, because the chart doesn't create one.

### _Scheduled volume snapshots and restore (optional):_

`besu-node` can snapshot a node's data disk on a schedule using [SnapScheduler](https://backube.github.io/snapscheduler/), an operator that creates CSI `VolumeSnapshot`s on a cron schedule and prunes old ones, and can create a node's disk from one of those snapshots. The values are the same as [ethereum-helm-charts](https://github.com/Consensys-Incorporated/ethereum-helm-charts) (`snapshot.*`, `restore.*`). It works with AWS and Azure managed disks, not `local-nvme`.

SnapScheduler isn't a dependency of the chart. Like the ServiceMonitor and kube-prometheus-stack, you install it in the cluster yourself, and the chart only adds a schedule for the node when `snapshot.enabled` is true. Without SnapScheduler, an enabled release fails to install with `no matches for kind "SnapshotSchedule"`.

You don't need to snapshot every node. Snapshot the ones that are slow to rebuild, usually an archive node (`dataStorageFormat: FOREST`, `syncMode: FULL`), which holds the full chain history. A snapshot can only be restored into a node with the same `dataStorageFormat`, because besu won't open a FOREST database as BONSAI, or the reverse.

**1. Snapshot support in the cluster.** The cluster needs the `VolumeSnapshot` CRDs and a snapshot controller. AKS ships both. On EKS, install the `snapshot-controller` add-on. Check with `kubectl get crd volumesnapshots.snapshot.storage.k8s.io`. See [Kubernetes volume snapshots](https://kubernetes.io/docs/concepts/storage/volume-snapshots/), [Azure Disk CSI snapshots](https://github.com/kubernetes-sigs/azuredisk-csi-driver/tree/master/deploy/example/snapshot) and [EKS CSI snapshot controller](https://docs.aws.amazon.com/eks/latest/userguide/csi-snapshot-controller.html).

**2. SnapScheduler**, once per cluster ([install docs](https://backube.github.io/snapscheduler/install.html)):

```bash
helm repo add backube https://backube.github.io/helm-charts/
helm install snapscheduler backube/snapscheduler -n snapscheduler --create-namespace
```

**3. Turn it on for a node.** For example, daily at 06:00 AEST, keeping a week of snapshots:

```yaml
snapshot:
  enabled: true
  schedule: "0 20 * * *"         # cron, evaluated in UTC; or @hourly | @daily | @weekly (the default)
  retention:
    expires: "168h"              # the defaults: delete after a week, keep at most 10
    maxCount: 7
```

The chart creates a `<fullname>-vss` SnapshotSchedule that selects the node's `data-<fullname>-0` PVC. It also creates a `<fullname>-vsc` VolumeSnapshotClass for the disk's driver: incremental on Azure, which Premium SSD v2 and Ultra Disk require, and tagged with the node's name, storage format and sync mode on AWS. To use an existing class instead, set `snapshot.snapshotClassName`. See [SnapScheduler usage](https://backube.github.io/snapscheduler/usage.html) for the schedule and retention options.

Check it with `kubectl get snapshotschedule -n <namespace>` (`status.nextSnapshotTime`) and `kubectl get volumesnapshot -n <namespace>`.

- **A snapshot isn't usable straight away.** The cloud copies the data in the background, and you can only restore from a snapshot once its `READYTOUSE` is `true`. A scheduled snapshot of a 50Gi Premium SSD v2 disk took about 10 minutes: Azure finished copying after 5, and the VolumeSnapshot showed ready about 5 minutes later. Larger disks take longer.
- **Snapshots are crash-consistent.** They're taken while besu is running, as if the power were pulled. Besu's database (RocksDB) is built to recover from that on startup.

**Restoring from a snapshot.** Set `restore.snapshot` to the name of a ready `VolumeSnapshot` in the release's namespace:

```yaml
restore:
  enabled: true
  snapshot: data-besu-node-archive-0-besu-node-archive-vss-202612082000
```

The chart adds the snapshot as the `dataSource` of the node's data disk. To see what that means, it helps to know how the disk is created. A node's StatefulSet doesn't hold its disk directly. It holds a volume claim template, a recipe that Kubernetes uses only to create the node's PVC when that PVC doesn't exist yet:

```
StatefulSet <fullname>
  └─ volume claim template: "a <pvcSizeLimit> disk, from <restore.snapshot>"   <- recipe; used only to CREATE the PVC
PVC data-<fullname>-0                                                          <- the claim, created once from the recipe
  └─ cloud disk                                                                <- the actual disk
```

Once the PVC exists, the PVC and its disk live on their own. Changing the recipe doesn't change them, and the recipe can't be changed in place anyway (`StatefulSet ... spec: Forbidden: updates to statefulset spec for fields other than ...`). The fields listed there, including the pod template with the image, args and resources, can still be changed.

- **Restore into a new release.** The StatefulSet is created with the snapshot in its recipe, and the PVC is created from the snapshot. Nothing else to do.
- **Restore an existing node in place.** Set `restore` in its values (the upgrade or sync is rejected until the next step), then delete the StatefulSet and the PVC: `kubectl delete statefulset <fullname>` and `kubectl delete pvc data-<fullname>-0`. The upgrade or sync then recreates the StatefulSet, and the PVC is created from the snapshot.
- **Afterwards, leave `restore` set.** Kubernetes ignores the snapshot once the PVC exists, so the node runs, snapshots and upgrades normally, including version changes. Removing `restore` is itself a recipe change and is rejected the same way, so only clear it when the StatefulSet is being recreated anyway (see below).

Deleting a StatefulSet never deletes its PVC: the chart's StatefulSets keep PVCs when deleted or scaled down (`persistentVolumeClaimRetentionPolicy` is `Retain`). A recreated StatefulSet finds the existing `data-<fullname>-0` by name and uses it. `kubectl delete statefulset <fullname> --cascade=orphan` also leaves the pod running, so the StatefulSet can be recreated without restarting besu.

#### Growing a node's disk

The chart doesn't grow disks. **You grow the PVC yourself.** Changing `storage.pvcSizeLimit` on an existing node only changes the recipe, which isn't allowed in place and wouldn't resize the disk anyway. Each node's StorageClass has `allowVolumeExpansion: true`, and disks can only grow, not shrink.

**1. Grow the PVC.** This is the part that matters:

```bash
kubectl -n <namespace> patch pvc data-<fullname>-0 \
  -p '{"spec":{"resources":{"requests":{"storage":"100Gi"}}}}'
kubectl -n <namespace> get pvc data-<fullname>-0 -w     # wait for CAPACITY to show the new size
```

The CSI driver grows the disk and the kubelet grows the filesystem. Afterwards the PVC and disk are 100Gi while the recipe still says the old size. That's harmless while the PVC exists: Argo CD and Flux don't manage the PVC, because the StatefulSet created it, so they won't shrink it back. You can stop here. The old recipe only matters if the PVC is deleted and created again. For besu that's usually acceptable, because every node holds the same chain and a node with a new disk can resync from its peers.

**2. Bring the values in line (recommended).** So that a re-created disk, or a restore from a snapshot of the larger disk, gets the right size, update the recipe too. Delete only the StatefulSet object, then set the new size and upgrade or sync:

```bash
kubectl -n <namespace> delete statefulset <fullname> --cascade=orphan    # pod and PVC keep running
```

```yaml
storage:
  pvcSizeLimit: "100Gi"
# restore: remove it here if it's still set; the StatefulSet is being recreated anyway
```

The new StatefulSet picks up the running pod and the existing PVC, so besu doesn't restart. Do this before restoring from snapshots taken after the resize: a disk created from a snapshot must be at least the snapshot's size, so a 100Gi snapshot can't be restored into a 50Gi recipe.

# Dell Unity CSM CSI Example — Design

Date: 2026-07-29  
Status: Approved for planning  
Repo: `~/projects/dell-unity-csm-csi`

## Goal

Provide an OpenShift application GitOps example that connects a bare-metal cluster to Dell Unity XT over iSCSI using Dell Container Storage Modules (CSM) CSI. Manifests use placeholders only; no real credentials or array details are committed.

## Scope

In scope:

- Application GitOps layout with Argo CD app-of-apps and syncwaves
- NMState policies for dedicated iSCSI/storage NIC static IPs (per-node templates)
- Worker MachineConfigs: enable `iscsid`, enable `multipathd`, Unity `multipath.conf`
- Dell CSM Operator Subscription
- `unity` namespace, ExternalSecret → `unity-config`, `ContainerStorageModule` CR
- iSCSI StorageClass, VolumeSnapshotClass
- Sample PVC + UBI demo pod

Out of scope:

- Real Unity / Unisphere credentials
- Cluster bootstrap / install-config
- Fibre Channel and NFS variants
- CSM replication / observability add-on modules
- Installing Kubernetes NMState Operator (documented prerequisite only)

## Architecture

```
OpenShift workers                    Dell Unity XT
┌─────────────────────┐              ┌──────────────────┐
│ iSCSI NIC (NMState) │─────────────▶│ iSCSI portals    │
│ iscsid + multipathd │              │ Unisphere API    │
│ CSI Unity node plugin│◀──REST/API──│ (mgmt endpoint)  │
└─────────────────────┘              └──────────────────┘
         ▲
         │ GitOps syncwaves
┌────────┴────────┐
│ app-of-apps     │
│ + applications/ │
└─────────────────┘
```

## Repository layout

```
dell-unity-csm-csi/
├── app-of-apps.yaml
├── applications/
│   ├── kustomization.yaml
│   ├── nmstate.yaml              # sync-wave-0
│   ├── machineconfigs.yaml       # sync-wave-1
│   ├── unity-ns.yaml             # sync-wave-2
│   ├── csm-operator.yaml         # sync-wave-3
│   ├── unity-secrets.yaml        # sync-wave-4
│   ├── csm-unity.yaml            # sync-wave-5
│   ├── storage.yaml              # sync-wave-6
│   └── examples.yaml             # sync-wave-7
├── nmstate/
├── machineconfigs/
├── unity-ns/
├── csm-operator/
├── unity-secrets/
├── csm-unity/
├── storage/
├── examples/
├── docs/superpowers/specs/
└── README.md
```

Kustomization resource lists must be ordered by syncwave, with `# sync-wave-N` comments on each line.

## Components

### NMState (`nmstate/`)

- One `NodeNetworkConfigurationPolicy` template per worker (document copy-per-node pattern).
- Static IPv4 on the dedicated iSCSI interface; `nodeSelector: kubernetes.io/hostname`.
- Placeholders: interface name, IP, prefix length, optional static route toward Unity iSCSI portals.
- Prerequisite: Kubernetes NMState Operator already installed on the cluster.

### MachineConfigs (`machineconfigs/`)

- Enable `iscsid.service` on workers.
- Enable `multipathd.service` on workers.
- Install `/etc/multipath.conf` with Dell Unity DM-MPIO settings (`vendor DellEMC`, `product Unity`).
- Ignition file contents use `data:` base64 `source` URLs (not `inline`) for MCO compatibility.
- MachineConfig role label: `worker`. README notes SNO/compact may also need `master`.

### CSM Operator (`csm-operator/`)

- Subscription for Dell Container Storage Modules from the certified Operator catalog into `openshift-operators`.
- Pin `channel` and `source` to values current at implementation time; document how to bump in README.

### Namespace & secrets (`unity-ns/`, `unity-secrets/`)

- Namespace: `unity`.
- ExternalSecrets Operator produces Secret `unity-config` from a remote key.
- Secret payload shape matches Dell CSM Unity config (`storageArrayList` with `arrayId`, `username`, `password`, `endpoint`, `skipCertificateValidation`, `isDefault`).
- Example ExternalSecret uses placeholders for ClusterSecretStore name and remote key; no secret values in git.

### ContainerStorageModule (`csm-unity/`)

- CR `ContainerStorageModule` named `unity` in namespace `unity`.
- `spec.driver.csiDriverType: unity`.
- `configVersion` pinned to a known-good Dell CSM release at implementation time (document upgrade path).
- `forceRemoveDriver: true` for clean teardown in lab/example use.

### Storage (`storage/`)

- StorageClass for iSCSI: provisioner `csi-unity.dellemc.com`, `protocol: iSCSI`, placeholders for `arrayId` and `storagepool`, thin provisioned, volume expansion enabled.
- VolumeSnapshotClass: driver `csi-unity.dellemc.com`, `deletionPolicy: Delete`.

### Examples (`examples/`)

- PVC requesting 8Gi on the Unity iSCSI StorageClass.
- Pod using `registry.access.redhat.com/ubi9/ubi` writing timestamp files under `/data`.

## Apply flow

1. Replace placeholders (node hostnames, NIC names, IPs, Unity `arrayId`, Unisphere URL, storage pool, ExternalSecret store references).
2. Ensure ExternalSecrets can create `unity-config` in `unity`.
3. Apply `app-of-apps.yaml` (or sync folders in syncwave order with `oc apply -k`).
4. Verify in order:
   - MachineConfigPools `UPDATED=True`
   - NodeNetworkConfigurationEnactment `SuccessfullyConfigured`
   - CSM Operator pods Running
   - `ContainerStorageModule` state `Succeeded`
   - StorageClass / VolumeSnapshotClass present
   - Sample PVC `Bound`, demo pod `Running`

## Failure cues

| Symptom | Likely cause |
| --- | --- |
| NNCE not SuccessfullyConfigured | Wrong interface, IP conflict, NMState Operator missing |
| iscsid/multipathd inactive after reboot | MachineConfig not applied or wrong MCP role |
| CSM not Succeeded | Missing/invalid `unity-config`, Unisphere reachability, cert settings |
| PVC Pending | Bad StorageClass params, pool name, host not registered / no path to portals |
| PVC Bound but pod mount fails | Multipath/iSCSI node plugin issue on that worker |

## Success criteria

- Repo applies cleanly as GitOps (Argo CD) or via ordered `oc apply -k`.
- No sensitive values in git.
- README documents placeholders, prerequisites, apply, and verify commands (RHEL/`oc` compatible).
- Example demonstrates dynamic iSCSI provisioning from Unity through Dell CSM CSI.

## Implementation notes

- YAML files use `.yaml` extension.
- Prefer OpenShift GitOps (Argo CD) Application manifests pointing at this repo paths.
- ExternalSecretsOperator for secrets: https://external-secrets.io/latest
- Align MachineConfig Ignition with patterns used in related storage examples (base64 data URLs).
- Target latest stable OpenShift; Dell CSM `configVersion` chosen from Dell docs at implement time.

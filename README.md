# Dell Unity CSM CSI (OpenShift GitOps Example)

Application GitOps example for Dell Unity XT **iSCSI** using Dell Container Storage Modules (CSM) CSI on OpenShift bare metal.

## Prerequisites

- OpenShift bare-metal cluster (latest stable)
- OpenShift GitOps (Argo CD) or ability to `oc apply -k`
- Kubernetes NMState Operator installed
- External Secrets Operator installed and a `ClusterSecretStore` (or `SecretStore`) available
- Dedicated iSCSI/storage NICs cabled to Unity iSCSI portals
- Unity XT Unisphere API reachable from the cluster
- Dell CSM Unity driver `configVersion` used by this example: `v2.16.0`

## Placeholders to replace

| Placeholder | Where | Example |
| --- | --- | --- |
| `REPLACE_NODE_HOSTNAME` | `nmstate/` | `worker-1.example.com` |
| `REPLACE_ISCSI_IFACE` | `nmstate/` | `ens3f1` |
| `REPLACE_NODE_ISCSI_IP` | `nmstate/` | `192.168.50.11` |
| `REPLACE_PREFIX_LENGTH` | `nmstate/` | `24` (integer, no quotes) |
| `REPLACE_UNITY_PORTAL_CIDR` | `nmstate/` routes (optional) | `192.168.50.0/24` |
| `REPLACE_ARRAY_ID` | `storage/`, secret remote | `APM00xxxxxx` |
| `REPLACE_USERNAME` | remote secret | `admin` |
| `REPLACE_PASSWORD` | remote secret | `***` |
| `REPLACE_UNISPHERE_HOST` | remote secret | `unity.example.com` |
| `REPLACE_STORAGE_POOL` | `storage/` | `pool1` |
| `REPLACE_CLUSTER_SECRET_STORE` | `unity-secrets/` | `vault-backend` |
| `REPLACE_REMOTE_KEY` | `unity-secrets/` | `openshift/unity-config` |
| `REPLACE_GIT_REPO_URL` | `app-of-apps.yaml`, `applications/` | `https://github.com/org/dell-unity-csm-csi.git` |
| `REPLACE_GIT_REVISION` | Argo apps | `main` |

Copy `nmstate/nncp-worker-example.yaml` once per node; use a unique hostname, iSCSI IP, and policy name for each.

## Secret shape (`unity-config`)

Remote secret must decode to a file key `config` with:

```yaml
storageArrayList:
  - arrayId: "REPLACE_ARRAY_ID"
    username: "REPLACE_USERNAME"
    password: "REPLACE_PASSWORD"
    endpoint: "https://REPLACE_UNISPHERE_HOST/"
    skipCertificateValidation: true
    isDefault: true
```

Never commit real values.

## Apply

```bash
# After replacing placeholders:
oc apply -f app-of-apps.yaml
# or syncwave order:
oc apply -k nmstate
oc apply -k machineconfigs
oc apply -k unity-ns
oc apply -k csm-operator
oc apply -k unity-secrets
oc apply -k csm-unity
oc apply -k storage
oc apply -k examples
```

**MachineConfigs:** manifests label role `worker`. On SNO or compact clusters, duplicate each MachineConfig with `machineconfiguration.openshift.io/role: master` so control-plane nodes also enable iscsid and multipathd.

## Upgrades

**CSM Operator** (`csm-operator/subscription.yaml`): edit `spec.channel` and/or `spec.source` (currently `stable` / `certified-operators`), commit, and sync. Confirm the new CSV and operator pods are Ready before changing the CSM CR.

**ContainerStorageModule** (`csm-unity/containerstoragemodule.yaml`): set `spec.driver.configVersion` (currently `v2.16.0`) to a version supported by your installed CSM Operator CSV per Dell CSM docs, apply, and wait for the CR to reconcile to `Succeeded`.

## Verify

Argo CD sync-wave 3 installs the operator and wave 5 applies the CSM CR, but OLM can lag—wait for Dell CSM operator pods and CRDs to be Ready in `openshift-operators` before expecting `ContainerStorageModule` `Succeeded`.

```bash
oc get mcp
oc get nnce
oc get pods -n openshift-operators | grep dell-csm
oc get crd | grep storage.dell.com
oc get csm -n unity
oc get sc,volumesnapshotclass | grep unity
oc get pvc,pod -n default | grep unity
```

On clusters with restricted SCC defaults, the demo pod in `default` may need an SCC adjustment (e.g. bind `anyuid` or use a namespace with a permissive SCC).

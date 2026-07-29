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
| `REPLACE_PREFIX_LENGTH` | `nmstate/` | `24` |
| `REPLACE_UNITY_PORTAL_CIDR` | `nmstate/` routes (optional) | `192.168.50.0/24` |
| `REPLACE_ARRAY_ID` | `storage/`, secret remote | `APM00xxxxxx` |
| `REPLACE_STORAGE_POOL` | `storage/` | `pool1` |
| `REPLACE_CLUSTER_SECRET_STORE` | `unity-secrets/` | `vault-backend` |
| `REPLACE_REMOTE_KEY` | `unity-secrets/` | `openshift/unity-config` |
| `REPLACE_GIT_REPO_URL` | `app-of-apps.yaml`, `applications/` | `https://github.com/org/dell-unity-csm-csi.git` |
| `REPLACE_GIT_REVISION` | Argo apps | `main` |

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

## Verify

```bash
oc get mcp
oc get nnce
oc get pods -n openshift-operators | grep dell-csm
oc get csm -n unity
oc get sc,volumesnapshotclass | grep unity
oc get pvc,pod -n default | grep unity
```

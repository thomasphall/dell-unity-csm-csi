# Dell Unity CSM CSI Example Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build an OpenShift application GitOps example that prepares workers for Dell Unity iSCSI and deploys Dell CSM CSI Unity with sample PVC/pod workloads.

**Architecture:** Argo CD app-of-apps syncs path-based Applications in syncwave order: NMState iSCSI NICs → MachineConfigs (`iscsid`/`multipathd`) → `unity` namespace → CSM Operator Subscription → ExternalSecret → ContainerStorageModule → StorageClass/VolumeSnapshotClass → demo PVC/pod. Secrets never live in git.

**Tech Stack:** OpenShift (latest stable), OpenShift GitOps (Argo CD), Kubernetes NMState Operator (prerequisite), MachineConfig, Dell CSM Operator (certified), External Secrets Operator, Dell Unity XT iSCSI CSI (`csi-unity.dellemc.com`).

## Global Constraints

- YAML files end in `.yaml`, not `.yml`
- No sensitive values in any git-tracked file (placeholders only)
- Secrets via ExternalSecretsOperator only
- Ignition file contents use `data:` base64 `source` URLs (not `inline`)
- Kustomization resources listed in syncwave order with `# sync-wave-N` comments
- Target OpenShift bare metal; RHEL/`oc`-compatible docs and commands
- Dell CSM Unity `configVersion`: `v2.16.0`
- CSM Operator install namespace: `openshift-operators`, channel `stable`, source `certified-operators`
- Driver namespace / CSM name: `unity`
- StorageClass provisioner: `csi-unity.dellemc.com`, protocol `iSCSI`

---

## File map

| Path | Responsibility |
| --- | --- |
| `README.md` | Prerequisites, placeholders, apply, verify |
| `app-of-apps.yaml` | Root Argo CD Application |
| `applications/*.yaml` | Per-path Argo CD Applications + kustomization |
| `nmstate/` | Per-node NNCP templates for iSCSI NICs |
| `machineconfigs/` | `iscsid`, `multipathd`, Unity `multipath.conf` |
| `unity-ns/` | Namespace `unity` |
| `csm-operator/` | Dell CSM Operator Subscription |
| `unity-secrets/` | ExternalSecret → `unity-config` |
| `csm-unity/` | `ContainerStorageModule` CR |
| `storage/` | StorageClass + VolumeSnapshotClass |
| `examples/` | Demo PVC + UBI pod |

---

### Task 1: README and directory skeleton

**Files:**
- Create: `README.md`
- Create: empty dirs via placeholder `.gitkeep` only where needed until Task 2+ adds real manifests: none required if later tasks create files immediately
- Test: file exists and documents placeholders

**Interfaces:**
- Consumes: approved design at `docs/superpowers/specs/2026-07-29-dell-unity-csm-csi-design.md`
- Produces: operator-facing README contract for placeholders and apply order

- [ ] **Step 1: Write README.md**

```markdown
# Dell Unity CSM CSI (OpenShift GitOps Example)

Application GitOps example for Dell Unity XT **iSCSI** using Dell Container Storage Modules (CSM) CSI on OpenShift bare metal.

## Prerequisites

- OpenShift bare-metal cluster (latest stable)
- OpenShift GitOps (Argo CD) or ability to `oc apply -k`
- Kubernetes NMState Operator installed
- External Secrets Operator installed and a `ClusterSecretStore` (or `SecretStore`) available
- Dedicated iSCSI/storage NICs cabled to Unity iSCSI portals
- Unity XT Unisphere API reachable from the cluster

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
```

- [ ] **Step 2: Verify README exists**

Run (PowerShell):

```powershell
Test-Path README.md
Select-String -Path README.md -Pattern "REPLACE_ARRAY_ID","External Secrets","v2.16.0" -SimpleMatch
```

Expected: `True`; matches for placeholders and External Secrets. (`v2.16.0` may appear only after Task 7 — if missing here, ensure Task 7 README bump or add `configVersion v2.16.0` note under Prerequisites now.)

Add under Prerequisites in README:

```markdown
- Dell CSM Unity driver `configVersion` used by this example: `v2.16.0`
```

- [ ] **Step 3: Commit**

```bash
git add README.md docs/superpowers/specs/2026-07-29-dell-unity-csm-csi-design.md docs/superpowers/plans/2026-07-29-dell-unity-csm-csi.md
git commit -m "$(cat <<'EOF'
docs: add Unity CSM CSI design, plan, and README

EOF
)"
```

On Windows PowerShell if heredoc unavailable:

```powershell
git add README.md docs/superpowers/specs/2026-07-29-dell-unity-csm-csi-design.md docs/superpowers/plans/2026-07-29-dell-unity-csm-csi.md
git commit -m "docs: add Unity CSM CSI design, plan, and README"
```

---

### Task 2: NMState iSCSI NIC policies

**Files:**
- Create: `nmstate/kustomization.yaml`
- Create: `nmstate/nncp-worker-example.yaml`
- Create: `applications/nmstate.yaml`
- Test: `kubectl kustomize nmstate` (or `oc kustomize nmstate`) renders NNCP

**Interfaces:**
- Consumes: placeholder names from README
- Produces: NNCP kind `NodeNetworkConfigurationPolicy` template workers copy per node

- [ ] **Step 1: Create nmstate manifests**

`nmstate/nncp-worker-example.yaml`:

```yaml
apiVersion: nmstate.io/v1
kind: NodeNetworkConfigurationPolicy
metadata:
  name: iscsi-nic-REPLACE_NODE_HOSTNAME
spec:
  nodeSelector:
    kubernetes.io/hostname: REPLACE_NODE_HOSTNAME
  desiredState:
    interfaces:
      - name: REPLACE_ISCSI_IFACE
        description: Dedicated iSCSI / Unity storage network
        type: ethernet
        state: up
        ipv4:
          enabled: true
          dhcp: false
          address:
            - ip: REPLACE_NODE_ISCSI_IP
              prefix-length: REPLACE_PREFIX_LENGTH
        ipv6:
          enabled: false
    # Optional: uncomment if Unity portals need an explicit route
    # routes:
    #   config:
    #     - destination: REPLACE_UNITY_PORTAL_CIDR
    #       next-hop-interface: REPLACE_ISCSI_IFACE
    #       next-hop-address: REPLACE_STORAGE_GATEWAY
```

Note: `prefix-length` must be an integer in the live file after placeholder replacement (e.g. `24`). Keep the token `REPLACE_PREFIX_LENGTH` in the example and document that it must become a number before apply.

`nmstate/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - nncp-worker-example.yaml
```

`applications/nmstate.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: dell-unity-nmstate
  namespace: openshift-gitops
  annotations:
    argocd.argoproj.io/sync-wave: "0"
spec:
  project: default
  source:
    repoURL: REPLACE_GIT_REPO_URL
    targetRevision: REPLACE_GIT_REVISION
    path: nmstate
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: false
      selfHeal: true
```

- [ ] **Step 2: Render kustomize**

```bash
oc kustomize nmstate
```

Expected: YAML containing `kind: NodeNetworkConfigurationPolicy` and `REPLACE_NODE_ISCSI_IP`.

- [ ] **Step 3: Commit**

```powershell
git add nmstate applications/nmstate.yaml
git commit -m "feat: add NMState iSCSI NIC policy template"
```

---

### Task 3: Worker MachineConfigs for iSCSI and multipath

**Files:**
- Create: `machineconfigs/kustomization.yaml`
- Create: `machineconfigs/99-workers-enable-iscsid.yaml`
- Create: `machineconfigs/99-workers-enable-multipathd.yaml`
- Create: `machineconfigs/99-workers-multipath-conf.yaml`
- Create: `applications/machineconfigs.yaml`
- Test: `oc kustomize machineconfigs` shows three MachineConfigs

**Interfaces:**
- Consumes: Dell Unity multipath.conf settings from Dell CSM OpenShift Unity docs
- Produces: worker role MachineConfigs enabling iSCSI initiator pathing

- [ ] **Step 1: Create MachineConfig manifests**

`machineconfigs/99-workers-enable-iscsid.yaml`:

```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  name: 99-workers-enable-iscsid
  labels:
    machineconfiguration.openshift.io/role: worker
spec:
  config:
    ignition:
      version: 3.4.0
    systemd:
      units:
        - name: iscsid.service
          enabled: true
```

`machineconfigs/99-workers-enable-multipathd.yaml`:

```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  name: 99-workers-enable-multipathd
  labels:
    machineconfiguration.openshift.io/role: worker
spec:
  config:
    ignition:
      version: 3.4.0
    systemd:
      units:
        - name: multipathd.service
          enabled: true
```

`machineconfigs/99-workers-multipath-conf.yaml`:

```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  name: 99-workers-multipath-conf
  labels:
    machineconfiguration.openshift.io/role: worker
spec:
  config:
    ignition:
      version: 3.4.0
    storage:
      files:
        - path: /etc/multipath.conf
          overwrite: true
          mode: 0400
          user:
            name: root
          group:
            name: root
          contents:
            source: data:text/plain;charset=utf-8;base64,ZGVmYXVsdHMgewogIHBvbGxpbmdfaW50ZXJ2YWwgNQogIGNoZWNrZXJfdGltZW91dCAxNQogIGRpc2FibGVfY2hhbmdlZF93d2lkcyB5ZXMKICBmaW5kX211bHRpcGF0aHMgbm8KfQpkZXZpY2VzIHsKICBkZXZpY2UgewogICAgdmVuZG9yICAgICAgICAgICAgICAgICAgIERlbGxFTUMKICAgIHByb2R1Y3QgICAgICAgICAgICAgICAgICBVbml0eQogICAgZGV0ZWN0X3ByaW8gICAgICAgICAgICAgICJ5ZXMiCiAgICBwYXRoX3NlbGVjdG9yICAgICAgICAgICAgInF1ZXVlLWxlbmd0aCAwIgogICAgcGF0aF9ncm91cGluZ19wb2xpY3kgICAgICJncm91cF9ieV9wcmlvIgogICAgcGF0aF9jaGVja2VyICAgICAgICAgICAgIHR1cgogICAgZmFpbGJhY2sgICAgICAgICAgICAgICAgIGltbWVkaWF0ZQogICAgZmFzdF9pb19mYWlsX3RtbyAgICAgICAgIDUKICAgIG5vX3BhdGhfcmV0cnkgICAgICAgICAgICAzCiAgICBycl9taW5faW9fcnEgICAgICAgICAgICAgMQogICAgbWF4X3NlY3RvcnNfa2IgICAgICAgICAgIDEwMjQKICAgIGRldl9sb3NzX3RtbyAgICAgICAgICAgICAxMAogIH0KfQ==
```

`machineconfigs/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - 99-workers-enable-iscsid.yaml
  - 99-workers-enable-multipathd.yaml
  - 99-workers-multipath-conf.yaml
```

`applications/machineconfigs.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: dell-unity-machineconfigs
  namespace: openshift-gitops
  annotations:
    argocd.argoproj.io/sync-wave: "1"
spec:
  project: default
  source:
    repoURL: REPLACE_GIT_REPO_URL
    targetRevision: REPLACE_GIT_REVISION
    path: machineconfigs
  destination:
    server: https://kubernetes.default.svc
    namespace: openshift-machine-config-operator
  syncPolicy:
    automated:
      prune: false
      selfHeal: true
```

- [ ] **Step 2: Render and spot-check base64**

```bash
oc kustomize machineconfigs | findstr /C:"99-workers-enable-iscsid" /C:"multipath.conf" /C:"iscsid.service"
```

Expected: hits for all three strings.

Decode check (PowerShell):

```powershell
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String("ZGVmYXVsdHMgewogIHBvbGxpbmdfaW50ZXJ2YWwgNQogIGNoZWNrZXJfdGltZW91dCAxNQogIGRpc2FibGVfY2hhbmdlZF93d2lkcyB5ZXMKICBmaW5kX211bHRpcGF0aHMgbm8KfQpkZXZpY2VzIHsKICBkZXZpY2UgewogICAgdmVuZG9yICAgICAgICAgICAgICAgICAgIERlbGxFTUMKICAgIHByb2R1Y3QgICAgICAgICAgICAgICAgICBVbml0eQogICAgZGV0ZWN0X3ByaW8gICAgICAgICAgICAgICJ5ZXMiCiAgICBwYXRoX3NlbGVjdG9yICAgICAgICAgICAgInF1ZXVlLWxlbmd0aCAwIgogICAgcGF0aF9ncm91cGluZ19wb2xpY3kgICAgICJncm91cF9ieV9wcmlvIgogICAgcGF0aF9jaGVja2VyICAgICAgICAgICAgIHR1cgogICAgZmFpbGJhY2sgICAgICAgICAgICAgICAgIGltbWVkaWF0ZQogICAgZmFzdF9pb19mYWlsX3RtbyAgICAgICAgIDUKICAgIG5vX3BhdGhfcmV0cnkgICAgICAgICAgICAzCiAgICBycl9taW5faW9fcnEgICAgICAgICAgICAgMQogICAgbWF4X3NlY3RvcnNfa2IgICAgICAgICAgIDEwMjQKICAgIGRldl9sb3NzX3RtbyAgICAgICAgICAgICAxMAogIH0KfQ=="))
```

Expected: plaintext containing `DellEMC` and `Unity`.

- [ ] **Step 3: Commit**

```powershell
git add machineconfigs applications/machineconfigs.yaml
git commit -m "feat: add worker iscsid and Unity multipath MachineConfigs"
```

---

### Task 4: Namespace, CSM Operator, secrets, and CSM CR

**Files:**
- Create: `unity-ns/namespace.yaml`
- Create: `unity-ns/kustomization.yaml`
- Create: `csm-operator/subscription.yaml`
- Create: `csm-operator/kustomization.yaml`
- Create: `unity-secrets/externalsecret-unity-config.yaml`
- Create: `unity-secrets/kustomization.yaml`
- Create: `csm-unity/containerstoragemodule.yaml`
- Create: `csm-unity/kustomization.yaml`
- Create: `applications/unity-ns.yaml`
- Create: `applications/csm-operator.yaml`
- Create: `applications/unity-secrets.yaml`
- Create: `applications/csm-unity.yaml`
- Test: `oc kustomize` each path

**Interfaces:**
- Consumes: ExternalSecrets store placeholders; Dell `configVersion v2.16.0`
- Produces: installable CSM Unity driver once `unity-config` Secret exists

- [ ] **Step 1: Namespace**

`unity-ns/namespace.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: unity
  labels:
    pod-security.kubernetes.io/enforce: privileged
    pod-security.kubernetes.io/audit: privileged
    pod-security.kubernetes.io/warn: privileged
```

`unity-ns/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - namespace.yaml
```

`applications/unity-ns.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: dell-unity-ns
  namespace: openshift-gitops
  annotations:
    argocd.argoproj.io/sync-wave: "2"
spec:
  project: default
  source:
    repoURL: REPLACE_GIT_REPO_URL
    targetRevision: REPLACE_GIT_REVISION
    path: unity-ns
  destination:
    server: https://kubernetes.default.svc
    namespace: unity
  syncPolicy:
    automated:
      prune: false
      selfHeal: true
```

- [ ] **Step 2: CSM Operator Subscription**

`csm-operator/subscription.yaml`:

```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: dell-csm-operator-certified
  namespace: openshift-operators
spec:
  channel: stable
  name: dell-csm-operator-certified
  source: certified-operators
  sourceNamespace: openshift-marketplace
  installPlanApproval: Automatic
```

`csm-operator/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - subscription.yaml
```

`applications/csm-operator.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: dell-unity-csm-operator
  namespace: openshift-gitops
  annotations:
    argocd.argoproj.io/sync-wave: "3"
spec:
  project: default
  source:
    repoURL: REPLACE_GIT_REPO_URL
    targetRevision: REPLACE_GIT_REVISION
    path: csm-operator
  destination:
    server: https://kubernetes.default.svc
    namespace: openshift-operators
  syncPolicy:
    automated:
      prune: false
      selfHeal: true
```

- [ ] **Step 3: ExternalSecret**

`unity-secrets/externalsecret-unity-config.yaml`:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: unity-config
  namespace: unity
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: REPLACE_CLUSTER_SECRET_STORE
    kind: ClusterSecretStore
  target:
    name: unity-config
    creationPolicy: Owner
    template:
      engineVersion: v2
      data:
        config: "{{ .config }}"
  data:
    - secretKey: config
      remoteRef:
        key: REPLACE_REMOTE_KEY
        property: config
```

`unity-secrets/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - externalsecret-unity-config.yaml
```

`applications/unity-secrets.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: dell-unity-secrets
  namespace: openshift-gitops
  annotations:
    argocd.argoproj.io/sync-wave: "4"
spec:
  project: default
  source:
    repoURL: REPLACE_GIT_REPO_URL
    targetRevision: REPLACE_GIT_REVISION
    path: unity-secrets
  destination:
    server: https://kubernetes.default.svc
    namespace: unity
  syncPolicy:
    automated:
      prune: false
      selfHeal: true
```

- [ ] **Step 4: ContainerStorageModule**

`csm-unity/containerstoragemodule.yaml`:

```yaml
apiVersion: storage.dell.com/v1
kind: ContainerStorageModule
metadata:
  name: unity
  namespace: unity
spec:
  driver:
    csiDriverType: unity
    configVersion: v2.16.0
    forceRemoveDriver: true
    replicas: 2
```

`csm-unity/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - containerstoragemodule.yaml
```

`applications/csm-unity.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: dell-unity-csm
  namespace: openshift-gitops
  annotations:
    argocd.argoproj.io/sync-wave: "5"
spec:
  project: default
  source:
    repoURL: REPLACE_GIT_REPO_URL
    targetRevision: REPLACE_GIT_REVISION
    path: csm-unity
  destination:
    server: https://kubernetes.default.svc
    namespace: unity
  syncPolicy:
    automated:
      prune: false
      selfHeal: true
```

- [ ] **Step 5: Render all four paths**

```bash
oc kustomize unity-ns
oc kustomize csm-operator
oc kustomize unity-secrets
oc kustomize csm-unity
```

Expected: `Namespace/unity`, `Subscription/dell-csm-operator-certified`, `ExternalSecret/unity-config`, `ContainerStorageModule` with `configVersion: v2.16.0`.

- [ ] **Step 6: Commit**

```powershell
git add unity-ns csm-operator unity-secrets csm-unity applications/unity-ns.yaml applications/csm-operator.yaml applications/unity-secrets.yaml applications/csm-unity.yaml
git commit -m "feat: add Unity namespace, CSM operator, secrets, and CSM CR"
```

---

### Task 5: StorageClass, VolumeSnapshotClass, and demo workload

**Files:**
- Create: `storage/storageclass-unity-iscsi.yaml`
- Create: `storage/volumesnapshotclass-unity.yaml`
- Create: `storage/kustomization.yaml`
- Create: `examples/pvc-unity.yaml`
- Create: `examples/pod-unity.yaml`
- Create: `examples/kustomization.yaml`
- Create: `applications/storage.yaml`
- Create: `applications/examples.yaml`
- Test: kustomize render; StorageClass name referenced by PVC

**Interfaces:**
- Consumes: provisioner `csi-unity.dellemc.com`; placeholders `REPLACE_ARRAY_ID`, `REPLACE_STORAGE_POOL`
- Produces: demo claim `pvc-unity` and pod `pod-unity` in `default`

- [ ] **Step 1: Storage manifests**

`storage/storageclass-unity-iscsi.yaml`:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: unity-iscsi
provisioner: csi-unity.dellemc.com
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: Immediate
parameters:
  protocol: iSCSI
  arrayId: REPLACE_ARRAY_ID
  storagepool: REPLACE_STORAGE_POOL
  thinProvisioned: "true"
  csi.storage.k8s.io/fstype: ext4
```

`storage/volumesnapshotclass-unity.yaml`:

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshotClass
metadata:
  name: vsclass-unity
driver: csi-unity.dellemc.com
deletionPolicy: Delete
```

`storage/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - storageclass-unity-iscsi.yaml
  - volumesnapshotclass-unity.yaml
```

`applications/storage.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: dell-unity-storage
  namespace: openshift-gitops
  annotations:
    argocd.argoproj.io/sync-wave: "6"
spec:
  project: default
  source:
    repoURL: REPLACE_GIT_REPO_URL
    targetRevision: REPLACE_GIT_REVISION
    path: storage
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: false
      selfHeal: true
```

- [ ] **Step 2: Examples**

`examples/pvc-unity.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-unity
  namespace: default
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 8Gi
  storageClassName: unity-iscsi
```

`examples/pod-unity.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-unity
  namespace: default
spec:
  containers:
    - name: ubi
      image: registry.access.redhat.com/ubi9/ubi
      command: ["bash", "-c"]
      args: ["while true; do touch /data/file-$(date +%s); sleep 20; done;"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: pvc-unity
```

`examples/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - pvc-unity.yaml
  - pod-unity.yaml
```

`applications/examples.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: dell-unity-examples
  namespace: openshift-gitops
  annotations:
    argocd.argoproj.io/sync-wave: "7"
spec:
  project: default
  source:
    repoURL: REPLACE_GIT_REPO_URL
    targetRevision: REPLACE_GIT_REVISION
    path: examples
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: false
      selfHeal: false
```

- [ ] **Step 3: Render**

```bash
oc kustomize storage
oc kustomize examples
```

Expected: StorageClass `unity-iscsi` with `protocol: iSCSI`; PVC `storageClassName: unity-iscsi`; image `registry.access.redhat.com/ubi9/ubi`.

- [ ] **Step 4: Commit**

```powershell
git add storage examples applications/storage.yaml applications/examples.yaml
git commit -m "feat: add Unity iSCSI StorageClass and demo PVC/pod"
```

---

### Task 6: App-of-apps wiring and end-to-end render check

**Files:**
- Create: `applications/kustomization.yaml`
- Create: `app-of-apps.yaml`
- Modify: `README.md` (confirm apply section matches final Application names)
- Test: `oc kustomize applications` lists syncwaves 0–7

**Interfaces:**
- Consumes: all `applications/*.yaml` from Tasks 2–5
- Produces: single root Application `dell-unity-csm-csi` syncing `applications/`

- [ ] **Step 1: applications/kustomization.yaml**

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - nmstate.yaml              # sync-wave-0
  - machineconfigs.yaml       # sync-wave-1
  - unity-ns.yaml             # sync-wave-2
  - csm-operator.yaml         # sync-wave-3
  - unity-secrets.yaml        # sync-wave-4
  - csm-unity.yaml            # sync-wave-5
  - storage.yaml              # sync-wave-6
  - examples.yaml             # sync-wave-7
```

- [ ] **Step 2: app-of-apps.yaml**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: dell-unity-csm-csi
  namespace: openshift-gitops
spec:
  project: default
  source:
    repoURL: REPLACE_GIT_REPO_URL
    targetRevision: REPLACE_GIT_REVISION
    path: applications
  destination:
    server: https://kubernetes.default.svc
    namespace: openshift-gitops
  syncPolicy:
    automated:
      prune: false
      selfHeal: true
```

- [ ] **Step 3: End-to-end local validation**

```bash
oc kustomize applications
oc kustomize nmstate
oc kustomize machineconfigs
oc kustomize unity-ns
oc kustomize csm-operator
oc kustomize unity-secrets
oc kustomize csm-unity
oc kustomize storage
oc kustomize examples
```

Expected: each command exits 0; applications output includes `sync-wave` annotations `"0"` through `"7"`.

Optional client dry-run if clustered:

```bash
oc apply --dry-run=client -k machineconfigs
oc apply --dry-run=client -k storage
```

Expected: `created (dry run)` / no schema errors for built-in kinds. CSM CR / ExternalSecret dry-run may fail without CRDs installed; that is acceptable offline.

- [ ] **Step 4: Commit**

```powershell
git add applications/kustomization.yaml app-of-apps.yaml README.md
git commit -m "feat: wire Argo CD app-of-apps for Unity CSM CSI example"
```

---

## Spec coverage checklist

| Spec requirement | Task |
| --- | --- |
| GitOps app-of-apps + syncwaves 0–7 | 6 |
| NMState per-node iSCSI IP templates | 2 |
| MachineConfigs iscsid + multipathd + Unity multipath.conf | 3 |
| Namespace `unity` | 4 |
| CSM Operator Subscription certified/stable | 4 |
| ExternalSecret → `unity-config` | 4 |
| ContainerStorageModule `unity` / `v2.16.0` | 4 |
| iSCSI StorageClass + VolumeSnapshotClass | 5 |
| Sample PVC + UBI pod | 5 |
| README placeholders / verify | 1, 6 |
| No secrets in git | 1, 4 |

## Execution handoff

Plan complete and saved to `docs/superpowers/plans/2026-07-29-dell-unity-csm-csi.md`.

**Two execution options:**

1. **Subagent-Driven (recommended)** — fresh subagent per task, review between tasks  
2. **Inline Execution** — execute tasks in this session with checkpoints  

Which approach?

# Momento Valkey Operator

A Kubernetes operator for managing [Valkey](https://valkey.io/) clusters. It handles cluster bootstrapping, topology changes, rolling image upgrades, and ACL management — all driven by Kubernetes custom resources.

## How it works

The operator introduces five custom resource types:

| Resource | Scope | Purpose |
|---|---|---|
| `ValkeyImage` | Cluster | Allowlist of approved Valkey container images |
| `ValkeyConfig` | Cluster | Named configuration bundles (image, resources, Valkey settings) |
| `ValkeyRole` | Cluster | Reusable command permission sets for ACLs |
| `ValkeyCluster` | Namespace | Provisions a cluster by referencing a config and specifying topology |
| `ValkeyMeteringRecord` | Namespace | Records a cluster's provisioned memory over time, for billing. Written by the operator in its own namespace — see [Usage metering](#usage-metering) |

The typical workflow is: define the images and configs you want to offer, then let teams provision clusters by creating `ValkeyCluster` resources in their namespaces.

---

## Prerequisites

- Kubernetes 1.27+
- Valkey 9.0.1 or newer (older image versions are rejected)
- `kubectl` configured against your cluster

---

## Install

### 1. Apply CRDs

```bash
kubectl apply -f https://github.com/momentohq/valkey-operator/releases/download/v0.11.0/crds.json
```

### 2. Deploy the operator

```bash
kubectl apply -f https://github.com/momentohq/valkey-operator/releases/download/v0.11.0/operator.yaml
```

> The operator image is pulled from Docker Hub at `gomomento/valkey-operator`.

Verify the operator is running:

```bash
kubectl -n valkey-operator rollout status deployment/valkey-operator
```

---

## Quick start

### 1. Register an image

`ValkeyImage` is the allowlist of container images clusters can use. Create one for the Valkey version you want to run:

```bash
kubectl apply -f - <<'EOF'
apiVersion: valkey.gomomento.com/v1alpha1
kind: ValkeyImage
metadata:
  name: valkey-9-0-1
spec:
  repository: valkey/valkey
  tag: "9.0.1"
  version: "9.0.1"
EOF
```

`version` must be full `MAJOR.MINOR.PATCH` and at least `9.0.1` — older
versions are rejected at admission. The operator also verifies the running
binary against the version floor before a node joins a cluster, so an image
whose `version` field doesn't match its actual binary is caught at
provisioning time (the cluster reports `Failed` with an explanation).

A `ValkeyImage` that is still referenced by a `ValkeyConfig` is protected
from deletion: `kubectl delete valkeyimage` marks it for deletion, but it
is only released once the last referencing config is gone.

### 2. Create a configuration

`ValkeyConfig` bundles an image reference, resource limits, and Valkey settings into a named profile. Clusters reference this profile rather than specifying settings directly.

```bash
kubectl apply -f - <<'EOF'
apiVersion: valkey.gomomento.com/v1alpha1
kind: ValkeyConfig
metadata:
  name: standard
spec:
  imageRef: valkey-9-0-1
  resources:
    cpu: "1"
    memory: "2Gi"
  valkey:
    maxmemory: "1500mb"
    maxmemory-policy: "allkeys-lru"
EOF
```

The `valkey` map takes ordinary `valkey.conf` settings. Settings the
operator manages for cluster integrity — authentication (`requirepass`,
`primaryauth`, …), ACLs (`aclfile`, `user`), TLS (`tls-*`), and `include` —
are rejected at admission.

### 3. Provision a cluster

Create a `ValkeyCluster` in the namespace where your application lives:

```bash
kubectl apply -f - <<'EOF'
apiVersion: valkey.gomomento.com/v1alpha1
kind: ValkeyCluster
metadata:
  name: my-cluster
  namespace: my-app
spec:
  configRef: standard
  shards: 3
  replicasPerShard: 1
EOF
```

Watch the cluster come up:

```bash
kubectl -n my-app get valkeycluster my-cluster -w
```

Once `STATE` shows `Active`, the cluster is ready.

---

## Common operations

### Scale shards

Increase or decrease the number of shards. The operator rebalances slot assignments automatically:

```bash
kubectl -n my-app patch valkeycluster my-cluster \
  --type merge -p '{"spec": {"shards": 6}}'
```

### Scale replicas

Add or remove replicas per shard:

```bash
kubectl -n my-app patch valkeycluster my-cluster \
  --type merge -p '{"spec": {"replicasPerShard": 2}}'
```

### Autoscaling

Instead of scaling shards by hand, let the operator scale them from live
utilization. Autoscaling is off unless `spec.autoscaling` is set:

```yaml
spec:
  configRef: standard
  shards: 3            # initial count only while autoscaling is enabled
  replicasPerShard: 1
  autoscaling:
    minShards: 3
    maxShards: 12
    scaleOut:               # opt into any combination of triggers
      memoryPercent: 80     # % of maxmemory (or the container memory limit)
      cpuPercent: 75        # % of the container CPU limit
      bandwidthMbps: 800    # absolute node throughput, in + out
    scaleIn:                # optional — omit to never scale in
      memoryPercent: 40
      cpuPercent: 30
```

**How it decides.** The operator samples utilization from every node every
30 seconds (visible on each ValkeyNode's status). If any primary's latest
sample is over any `scaleOut` threshold, one shard is added (replicas
don't trigger scale-out — their memory mirrors the primary's, and resync
spikes don't indicate keyspace pressure — but a busy replica still blocks
scale-in). If every
node's **peak** utilization over a sliding window (`scaleInWindowSeconds`,
default 300) stays under every `scaleIn` threshold, one shard is removed —
a momentary lull during a busy period won't shed capacity, and a
freshly-added node blocks scale-in until it has a full window of history.
Decisions are only made when the cluster is fully converged (no joins,
leaves, or slot migrations in flight), and each direction has a cooldown
(`scaleOutCooldownSeconds`, default 180; `scaleInCooldownSeconds`, default
900).

**What to watch.** While autoscaling is enabled, `spec.shards` is only the
initial count — `minShards`/`maxShards` are the levers. The current target
is published at `status.autoscaling.desiredShards` (the `DESIRED SHARDS`
column in `kubectl get valkeyclusters`), and every decision is emitted as
a Kubernetes Event on the cluster:

```bash
kubectl -n my-app get events --field-selector reason=ScaleOut
# ScaleOut  1 -> 2 shards: node my-cluster-a1b2c memory 84.2% >= 80%
```

Thresholds are validated at admission: `maxShards >= minShards`, and each
`scaleIn` threshold must be below its `scaleOut` counterpart. Percentage
triggers need a computable denominator — `memoryPercent` uses `maxmemory`
when the config sets one (otherwise the container memory limit), and
`cpuPercent` requires a CPU limit in the config.

### Switch config

Move a cluster to a different `ValkeyConfig` — for example to change its resource profile:

```bash
kubectl -n my-app patch valkeycluster my-cluster \
  --type merge -p '{"spec": {"configRef": "large"}}'
```

The operator will perform a rolling upgrade to apply the new config.

### Upgrade image

Register a new `ValkeyImage` for the new version and point the config to it. The operator performs a rolling upgrade across every cluster that references the config:

```bash
# Register the new image version
kubectl apply -f - <<'EOF'
apiVersion: valkey.gomomento.com/v1alpha1
kind: ValkeyImage
metadata:
  name: valkey-9-0-2
spec:
  repository: valkey/valkey
  tag: "9.0.2"
  version: "9.0.2"
EOF

# Update the config to point to the new image
kubectl patch valkeyconfig standard \
  --type merge -p '{"spec": {"imageRef": "valkey-9-0-2"}}'
```

All clusters using `standard` config will begin a rolling upgrade immediately.

### Config inheritance

Use `baseRef` to share common settings across multiple configs without repeating them:

```bash
kubectl apply -f - <<'EOF'
apiVersion: valkey.gomomento.com/v1alpha1
kind: ValkeyConfig
metadata:
  name: base
spec:
  imageRef: valkey-9-0-1
  valkey:
    maxmemory-policy: "allkeys-lru"
---
apiVersion: valkey.gomomento.com/v1alpha1
kind: ValkeyConfig
metadata:
  name: small
spec:
  baseRef: base
  resources:
    cpu: "0.5"
    memory: "512Mi"
  valkey:
    maxmemory: "400mb"
---
apiVersion: valkey.gomomento.com/v1alpha1
kind: ValkeyConfig
metadata:
  name: large
spec:
  baseRef: base
  resources:
    cpu: "4"
    memory: "16Gi"
  valkey:
    maxmemory: "14000mb"
EOF
```

### ACL management

Use `ValkeyRole` to define reusable command permission sets, then bind users to them on a `ValkeyCluster`.

**Create a role:**

```bash
kubectl apply -f - <<'EOF'
apiVersion: valkey.gomomento.com/v1alpha1
kind: ValkeyRole
metadata:
  name: read-write
spec:
  categories:
    - name: read
      access: allow
    - name: write
      access: allow
EOF
```

**Bind a user to the cluster** (password must be provided as a SHA-256 hex hash):

```bash
kubectl -n my-app patch valkeycluster my-cluster --type merge -p '{
  "spec": {
    "acl": [
      {
        "username": "app-user",
        "passwordHashes": ["<sha256-hex-of-password>"],
        "permissions": [
          {
            "roleRef": "read-write",
            "keys": [{"pattern": "myapp:*", "access": "readwrite"}]
          }
        ]
      }
    ]
  }
}'
```

ACL changes propagate to all cluster nodes without a restart.

**Rotate a password** — add the new hash alongside the old one, update your clients, then remove the old hash:

```bash
kubectl -n my-app patch valkeycluster my-cluster --type merge -p '{
  "spec": {
    "acl": [
      {
        "username": "app-user",
        "passwordHashes": ["<old-hash>", "<new-hash>"],
        "permissions": [
          {
            "roleRef": "read-write",
            "keys": [{"pattern": "myapp:*", "access": "readwrite"}]
          }
        ]
      }
    ]
  }
}'
```

### Enable TLS

When TLS is enabled the cluster runs TLS-only: client traffic, replication, and the cluster bus are all encrypted. The plain port is closed.

The operator does not manage certificates. Create a `kubernetes.io/tls` Secret in the cluster's namespace containing `tls.crt`, `tls.key`, and `ca.crt`. The certificate must include SANs covering `{cluster}.{namespace}.svc.cluster.local` and `*.{cluster}.{namespace}.svc.cluster.local`.

Reference the Secret in `spec.tls.secretRef`:

```bash
kubectl apply -f - <<'EOF'
apiVersion: valkey.gomomento.com/v1alpha1
kind: ValkeyCluster
metadata:
  name: my-cluster
  namespace: my-app
spec:
  configRef: standard
  shards: 3
  replicasPerShard: 1
  tls:
    secretRef: my-cluster-tls
EOF
```

Connect once the cluster is `Active` (from inside the cluster):

```bash
valkey-cli -h my-cluster.my-app.svc.cluster.local --tls --cacert ca.crt -p 6379 PING
```

**Cert rotation** — update the Secret's data; the operator reloads the new cert on all pods without a restart. For CA rotation, include both old and new CA PEM blocks in `ca.crt` during the transition, then remove the old CA once rotation is complete.

> TLS cannot be enabled/disabled on an existing cluster, it must be set at creation time.

### Provision certificates with cert-manager

The operator consumes a `kubernetes.io/tls` Secret but does not create or renew it. In production the recommended way to produce and rotate that Secret is [cert-manager](https://cert-manager.io). cert-manager issues the certificate, writes it into a Secret in the right shape, and renews it automatically before expiry — and the operator reloads each renewal across the cluster without restarting pods.

This requires cert-manager to be installed in the cluster (`kubectl get pods -n cert-manager` should show it running).

**1. An issuer to sign the certificate.** If you already run a cert-manager `Issuer`/`ClusterIssuer` backed by your own CA or HashiCorp Vault, use it and skip to step 2. Otherwise create a self-signed CA dedicated to this cluster — a one-time bootstrap `SelfSigned` Issuer signs a long-lived CA, and a `CA` Issuer then signs the cluster's leaf certificates from it:

```bash
kubectl apply -f - <<'EOF'
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: selfsigned-bootstrap
  namespace: my-app
spec:
  selfSigned: {}
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: valkey-ca
  namespace: my-app
spec:
  isCA: true
  commonName: my-app-valkey-ca
  secretName: valkey-ca-keypair
  duration: 87600h   # 10y — keep the CA long-lived
  renewBefore: 720h
  privateKey:
    algorithm: ECDSA
    size: 256
  issuerRef:
    name: selfsigned-bootstrap
    kind: Issuer
    group: cert-manager.io
---
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: valkey-ca-issuer
  namespace: my-app
spec:
  ca:
    secretName: valkey-ca-keypair
EOF
```

> Use a private-CA issuer (`CA`, `SelfSigned`, or Vault) — not a public ACME issuer like Let's Encrypt. Two reasons: the certificate's SANs are internal `*.svc.cluster.local` names, and ACME can only issue for public domains you can prove control of via an HTTP/DNS challenge — there is nothing for it to validate in-cluster. A private CA issuer also populates `ca.crt` in the Secret, which the cluster needs to verify peer certificates on replication and the cluster bus; ACME issuers do not. Internal workload certificates like these are precisely the private-CA use case — the same pattern service meshes use for in-cluster mTLS.

**2. A `Certificate` for the cluster.** Its `secretName` is the Secret the `ValkeyCluster` will reference. Two requirements are easy to miss:

- **`dnsNames`** must list the cluster's two service SANs exactly — substitute your cluster name and namespace.
- **`usages`** must include both `server auth` and `client auth`. Each node serves TLS to clients *and* opens TLS connections to its peers for replication and the cluster bus, so it acts as a TLS client too — a server-auth-only certificate causes peer connections to fail.

```bash
kubectl apply -f - <<'EOF'
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: my-cluster-tls
  namespace: my-app
spec:
  secretName: my-cluster-tls
  duration: 2160h     # 90d
  renewBefore: 360h   # 15d
  privateKey:
    algorithm: ECDSA
    size: 256
    rotationPolicy: Always
  usages:
    - server auth
    - client auth
  dnsNames:
    - my-cluster.my-app.svc.cluster.local
    - "*.my-cluster.my-app.svc.cluster.local"
  issuerRef:
    name: valkey-ca-issuer
    kind: Issuer
    group: cert-manager.io
EOF
```

**3. Point the cluster at the Secret.** Set `spec.tls.secretRef` to the same name as `secretName` above (see [Enable TLS](#enable-tls)):

```yaml
spec:
  tls:
    secretRef: my-cluster-tls
```

**Renewal is automatic.** cert-manager renews the leaf before expiry (per `renewBefore`) and rewrites the same Secret in place; the operator reloads the new certificate on every node with no restart and no dropped connections. Because leaf renewal keeps the same CA, no extra coordination is needed — keep the CA itself long-lived so it does not rotate underneath the running cluster. To rotate the CA, follow the bundle procedure under [Enable TLS](#enable-tls).

### Zone-aware placement

Pin a cluster to specific availability zones, and control how strictly each shard's nodes are spread across them:

```bash
kubectl apply -f - <<'EOF'
apiVersion: valkey.gomomento.com/v1alpha1
kind: ValkeyCluster
metadata:
  name: my-cluster
  namespace: my-app
spec:
  configRef: standard
  shards: 3
  replicasPerShard: 1
  placement:
    zones:
      - us-east-1a
      - us-east-1b
      - us-east-1c
    zoneSpread: required
    nodeSelector:
      node-pool: cache
EOF
```

- **`zones`** — restricts the cluster's pods to these availability zones. The operator enforces this with a required `nodeAffinity` on the `topology.kubernetes.io/zone` node label.
- **`nodeSelector`** — a map of node labels passed through verbatim to the pods' `nodeSelector`. Use it to pin the cluster to a specific node pool. It composes with `zones` — Kubernetes ANDs `nodeSelector` with `nodeAffinity`, so a pod must satisfy both the selector labels and (if set) the zone restriction.
- **`zoneSpread`** — controls how strictly each shard's nodes are spread across zones. The operator attaches a per-shard zone `topologySpreadConstraint` (`maxSkew: 1` over `topology.kubernetes.io/zone`) to every pod; `zoneSpread` selects its `whenUnsatisfiable` mode:
  - **`bestEffort`** — `whenUnsatisfiable: ScheduleAnyway`. Spreading is a soft preference: the scheduler favors it when scoring nodes, but will colocate a shard's nodes in one zone when other factors (capacity, image locality) outweigh it.
  - **`required`** — `whenUnsatisfiable: DoNotSchedule`. The scheduler will not place a pod where it would put two of a shard's nodes in the same zone. If no node satisfies the constraint, the pod stays `Pending` until one does — for example, until the cluster autoscaler provisions a node in the needed zone. This guarantees a single-zone outage never takes out a whole shard, at the cost of pods waiting on capacity rather than colocating.

  In `required` mode the operator additionally attaches a **cluster-wide** zone spread constraint, which keeps the *whole cluster* balanced across zones — per-shard spread alone doesn't ensure that, since every shard could split across the same two zones and leave a third empty. This constraint is always soft (`ScheduleAnyway`): Kubernetes permits only one hard zone spread constraint per pod, and the per-shard one holds it. So in `required` mode per-shard spread is guaranteed and cluster-wide balance is strongly preferred but not guaranteed.

`zoneSpread` affects only zone spreading. The operator separately spreads each shard's pods across hosts (a `topologySpreadConstraint` over `kubernetes.io/hostname`); that one is always best-effort and `zoneSpread` does not change it.

`zoneSpread` is optional. When omitted, it inherits the operator-wide default — `bestEffort`, unless changed in [operator configuration](#operator-configuration).

#### Changing placement on a running cluster

`zones` and `nodeSelector` are **hard constraints** — they pin pods to nodes, so the only way to honor a change is to move the pods. Editing either triggers a **rolling replacement**: the operator replaces every pod, one shard at a time, with a pod that satisfies the new constraints. It always brings up a replacement and (for primaries) fails over to it *before* retiring the old pod, so the rollout is non-disruptive to availability — but it does incur a failover per shard, like an image upgrade.

> **Heads up:** if the new placement is unsatisfiable (e.g. a `nodeSelector` no node matches, or a zone with no capacity), the replacement pod stays `Pending` and the rollout stalls on that shard. Existing pods are left running and serving — no data is lost — and the rollout resumes on its own once a matching node is available (for example, after the cluster autoscaler provisions one).

`zoneSpread`, by contrast, is a soft scheduler preference, so changing it does **not** replace existing pods — the new mode applies only to pods created afterward (during a later scale-up, upgrade, or replacement).

### Pod annotations

`spec.podAnnotations` is a map of annotations the operator applies verbatim to every Pod it creates for the cluster. Use it for tooling that reads pod annotations — metrics scrape configuration, service-mesh sidecar injection, cost-allocation tags, and the like.

```yaml
apiVersion: valkey.gomomento.com/v1alpha1
kind: ValkeyCluster
metadata:
  name: my-cluster
spec:
  configRef: my-config
  shards: 3
  replicasPerShard: 1
  podAnnotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "6379"
```

- The annotations land on the Pods only, not on the operator's other resources (Services, ConfigMaps, Secrets).
- Keys under the operator's own `valkey.gomomento.com/` prefix are reserved; the CRD rejects them at apply time.
- Editing `podAnnotations` is reconciled onto existing pods in place — the operator patches the new and changed keys onto live pods without recreating them, so changes propagate without a rolling restart. Annotations set on the pods by other controllers are left untouched.
- **Removing** a key from `podAnnotations` does not strip it from running pods — on a live pod the operator can't tell its own annotation from one another controller added. Removals take effect when a pod is next replaced (for example, during an image upgrade or node replacement).

---

## Operator configuration

The operator reads optional process-level settings from a `valkey-operator-config` ConfigMap that is included in `operator.yaml`. Each setting is optional: an unset value falls back to a built-in default, and an invalid value stops the operator at startup rather than letting it run with surprising behavior.

| ConfigMap key | Default | Effect |
|---|---|---|
| `defaultZoneSpread` | `bestEffort` | Default value for `placement.zoneSpread` on clusters that don't set it themselves — one of `bestEffort` or `required`. See [Zone-aware placement](#zone-aware-placement). |

Settings are read once at startup, so changing one means editing the ConfigMap and restarting the operator:

```bash
kubectl -n valkey-operator patch configmap valkey-operator-config \
  --type merge -p '{"data": {"defaultZoneSpread": "required"}}'
kubectl -n valkey-operator rollout restart deployment/valkey-operator
```

A `placement.zoneSpread` set on an individual `ValkeyCluster` always overrides this default.

---

## Usage metering

The operator records how much memory each cluster has provisioned over time, as GB-hours, in a `ValkeyMeteringRecord`. Momento bills from these records — you export them and send them in; nothing is transmitted anywhere automatically.

Records live in the operator's namespace — one for each Valkey cluster — and are kept after that cluster is deleted.

### How memory is determined

A node is metered whether or not you set a memory limit. The first of these that applies wins:

| Source | Used when |
|---|---|
| `Reserved` | The config sets `resources.memory` — the capacity actually reserved for the pod. |
| `MaxMemory` | No container limit, but the config sets `maxmemory`. |
| `Observed` | Neither is set, so the peak memory the node was seen holding is used instead. |
| `Floor` | The figure is below the per-node minimum of 100 MB, or the node has no measurements yet. |

### Export

```bash
kubectl get valkeymeteringrecords -n valkey-operator -o json > usage.json
```

### Deletion is protected

Records hold a finalizer, so `kubectl delete` on one is accepted but does not complete. Confirm with an annotation once you have exported it:

```bash
kubectl annotate valkeymeteringrecord <name> -n valkey-operator \
  valkey.gomomento.com/release=true
```

A record for a deleted cluster cannot be reconstructed — nothing recreates it — so export before releasing.

---

## Check cluster status

```bash
# Overall state
kubectl -n my-app get valkeycluster

# Full status including pod list, message, and conditions
kubectl -n my-app describe valkeycluster my-cluster

# Operator logs
kubectl -n valkey-operator logs deployment/valkey-operator
```

### States

| State | Meaning |
|---|---|
| `Creating` | Bootstrap in progress. The spec is frozen until the cluster reaches `Active` — edits are rejected at admission. |
| `Active` | The cluster is formed and serving. |
| `Updating` | A rolling change (upgrade, scale, reshard) is in progress, or the cluster lost every active member and is being rebuilt (see `Available` below). |
| `Invalid` | A running cluster hit a recoverable problem — most commonly a broken or expired TLS Secret. `status.message` explains what's wrong. Fix the underlying issue (correct or rotate the Secret) and the cluster returns to `Active` on its own; no need to recreate it. Never entered during creation. |
| `Failed` | Terminal: the cluster could not be created — for example, its TLS Secret is missing or invalid, or the image's binary is older than the supported Valkey version floor. `status.message` explains; delete and recreate the cluster to retry. Prerequisites like TLS Secrets must exist and be valid before the cluster is created. |

For TLS clusters, the operator also maintains a `CertificateExpiringSoon`
condition in `status.conditions`: it turns `True` when the cert is within
30 days of expiry (the cluster stays `Active`). Alert on it to catch
rotations before they lapse.

If every active member of a cluster is lost — for example, a cluster
without replicas whose only pod is OOMKilled — its data is gone. The operator
reports this as:

- state `Updating`, and `False` in the `Available` column of
  `kubectl get valkeycluster`
- an `Available` condition with status `False` and reason `TotalLoss`
- `status.message` naming the lost pods and why each was lost (for example
  `my-cluster-ab12c: OOMKilled`)
- a `Warning` event with reason `TotalLoss`, shown by `kubectl describe`,
  published once when the loss is first detected

The operator then rebuilds the cluster automatically, empty: a new pod
comes up as a primary owning every slot, and from there the cluster grows
back to its configured shards and replicas the same way it scales. The lost
pods are retired along the way. Once the new primary serves, the `Available`
condition turns `True` with reason `RebuiltAfterTotalLoss` and the message
clears; the state returns to `Active` when the rebuild finishes. Nothing the
cluster held before the loss comes back. A cluster without replicas loses a
shard's data whenever that shard's pod is lost, so use replicas wherever the
data matters.

The `Available` condition is written only after such a loss, so a cluster
that never lost availability shows an empty `Available` column. Alert on
`Available=False`.

---

## Upgrade the operator

Apply the updated CRDs and operator manifest:

```bash
kubectl apply -f https://github.com/momentohq/valkey-operator/releases/download/v0.11.0/crds.json
kubectl apply -f https://github.com/momentohq/valkey-operator/releases/download/v0.11.0/operator.yaml
kubectl -n valkey-operator rollout status deployment/valkey-operator
```

A cluster that earlier versions left stuck after losing every member (see
[Check cluster status](#check-cluster-status)) is rebuilt empty as soon as the
upgraded operator starts.

---

## Uninstall

> These commands reference `v0.11.0`. If you installed a different version, use that one instead — check the deployed tag with `kubectl -n valkey-operator get deployment valkey-operator -o jsonpath='{.spec.template.spec.containers[0].image}'`.

Metering records hold a finalizer, so they must be exported and released before the operator can be removed. Do this in order — releasing while clusters still exist would let the operator recreate the records, and releasing after the operator is gone leaves nothing to process the annotation.

```bash
# Remove all clusters across all namespaces (this deletes the Valkey pods)
kubectl delete valkeycluster --all -A

# Export the metering records — this is your only copy
kubectl get valkeymeteringrecords -n valkey-operator -o json > usage-final.json

# Release the records for deletion, with the operator still running
kubectl annotate valkeymeteringrecords -n valkey-operator --all \
  valkey.gomomento.com/release=true

# Remove the operator
kubectl delete -f https://github.com/momentohq/valkey-operator/releases/download/v0.11.0/operator.yaml

# Remove CRDs — also deletes any remaining custom resources
kubectl delete -f https://github.com/momentohq/valkey-operator/releases/download/v0.11.0/crds.json
```

The release step issues one request per record, so on a large fleet it can take a few minutes. It is safe to re-run.

---

## Links

- [GitHub repository](https://github.com/momentohq/valkey-operator)
- [Releases & changelog](https://github.com/momentohq/valkey-operator/releases)

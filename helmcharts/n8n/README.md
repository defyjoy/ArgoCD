# n8n

Fair-code workflow automation. Wrapper around the upstream
[community-charts n8n chart](https://artifacthub.io/packages/helm/community-charts/n8n)
(`1.24.43`, image `n8nio/n8n:2.41.6`).

- **Cluster:** `hub` only, gated on the `n8n: "true"` label in
  `helmcharts/argocd/templates/cluster/hub-cluster-secret.yaml`
  (ApplicationSet: `helmcharts/argocd-apps/templates/applicationsets/n8n-as.yaml`).
- **Namespace:** `n8n`, PodSecurity `restricted`. The upstream chart already ships pod- and
  container-level `securityContext` that satisfy it.
- **URL:** `https://n8n.home.arpa` (also answers on plain `http://`).

Upstream values nest under the `n8n:` key. Wrapper-owned values (`domain`, `httpRoute`,
`externalSecrets`) live at the top level. The upstream schema rejects unknown keys, so there is
no `n8n.enabled` toggle and the dependency has no `condition:`.

## Configuration

### Encryption key comes from Vault, not from the chart

```yaml
externalSecrets:
  enabled: true
  secretStore: vault-secretstore
  vaultProperty: encryption-key
  targetName: n8n-encryption-key

n8n:
  existingEncryptionKeySecret: n8n-encryption-key
```

```yaml
externalSecrets:
  vaultPath: hub/n8n
```

Left to itself, the upstream chart builds `N8N_ENCRYPTION_KEY` with Helm `lookup()` and falls
back to a random hex value. **Argo CD does not run `lookup()`**, so every render would create a
new key. `selfHeal` would then overwrite the Secret, and n8n could no longer decrypt any stored
credential. Setting `existingEncryptionKeySecret` stops the chart from rendering that Secret.
The key is delivered by `templates/encryption-key-externalsecret.yaml` instead.

The store's mount is `kv` (KV v2, OpenBao), so `vaultPath: hub/n8n` resolves to `kv/hub/n8n`.
n8n is not an Alarmify component, so it sits under the generic `<cluster>/<app>` layout instead of
`alarmify/<cluster>/...`.

The pod mounts this Secret with `envFrom` and stays in `CreateContainerConfigError` until it
exists. Seed the key once, before the first sync:

```bash
bao kv put kv/hub/n8n encryption-key="$(openssl rand -hex 32)"
```

**Never rotate this value after workflows hold credentials.** Every saved credential is
encrypted with it. n8n also writes the key into `/home/node/.n8n/config` on the PVC and refuses
to start if the env value doesn't match it.

### HTTPRoute

```yaml
httpRoute:
  hostnames:
    - n8n.home.arpa
  parentRefs:
    - { name: cilium-gateway, namespace: cilium-gateway, sectionName: http }
    - { name: cilium-gateway, namespace: cilium-gateway, sectionName: https }
```

The upstream chart only knows `Ingress`, so the route is a wrapper template
(`templates/httproute.yaml`) that points at the chart's Service on port 5678. The template
recomputes the upstream `n8n.fullname` logic: when the release name already contains `n8n`
(it is `local-n8n` on hub), the Service is just the release name, not `<release>-n8n`. The first
version hard-coded `<release>-n8n`, and the route failed with `BackendNotFound` on both listeners. The base
`hostnames: []` is deliberately empty and the template `required`s it, so a missing overlay
fails loudly instead of creating a route that matches nothing. The hostname and both listeners
live in `values/hub.yaml`. Hub's `https` listener terminates the self-signed `*.home.arpa`
certificate from `helmcharts/cilium-gateway`. `backendRefs` spells out `group`, `kind` and
`weight` so that the API server's defaults don't show up as Argo CD drift.

Name resolution: in-cluster, `n8n.home.arpa` is pinned to the gateway's address `192.168.7.10`
in `helmcharts/argocd/templates/kube-system/core-dns-cofigmap.yaml`. LAN clients need the same
record on the LAN resolver (`192.168.1.100`).

### Public URLs

```yaml
n8n:
  main:
    editorBaseUrl: https://n8n.home.arpa
    extraEnvVars:
      N8N_PROXY_HOPS: "1"
      N8N_WEBHOOK_URL: https://n8n.home.arpa/
```

Without a webhook base URL, n8n shows webhook and OAuth callback URLs as
`http://localhost:5678/`, which no external caller can reach. It is set as `N8N_WEBHOOK_URL`
through `extraEnvVars`, **not** the chart's `webhook.url`, which renders the deprecated
`WEBHOOK_URL`. `N8N_WEBHOOK_URL` covers both test and production webhooks. `N8N_PROXY_HOPS: "1"` makes n8n trust the gateway's
`X-Forwarded-*` headers, so it logs real client IPs and sees the real protocol. n8n sets a
`Secure` session cookie by default, so **log in over `https://`**. Over plain HTTP the browser
drops the cookie and the login loops.

### Storage: SQLite on Longhorn, single replica, `Recreate`

```yaml
n8n:
  strategy:
    type: Recreate
  db:
    type: sqlite
  main:
    persistence:
      enabled: true
      storageClass: longhorn
      accessMode: ReadWriteOnce
      size: 5Gi
```

Workflows, executions and credentials are all in `/home/node/.n8n/database.sqlite` on this PVC.
The upstream default `RollingUpdate` (25% surge) would start a second pod during every rollout.
That pod either hangs on the RWO Longhorn attach from another node, or opens the same SQLite file
from two processes. `Recreate` stops the old pod first. The PVC carries upstream's
`helm.sh/resource-policy: keep`, so deleting the Application does not delete the data.

Moving to Postgres later means setting `db.type: postgresdb` plus an `externalPostgresql`
block whose password comes from Vault. The data does not migrate by itself; use
`n8n export:workflow` / `export:credentials` first.

### Settings pinned ahead of n8n deprecations

n8n 2.41 logs deprecation warnings for these settings. Each one is set explicitly so a future n8n
upgrade cannot change behaviour silently.

```yaml
n8n:
  binaryData:
    mode: filesystem
  taskRunners:
    mode: external
  main:
    extraEnvVars:
      N8N_UNVERIFIED_PACKAGES_ENABLED: "true"
      N8N_COMPRESSION_NODE_MAX_DECOMPRESSED_SIZE_BYTES: "2147483648"
      N8N_COMPRESSION_NODE_MAX_ZIP_ENTRIES: "5000"
```

| Setting | Why |
|---|---|
| `binaryData.mode: filesystem` | In-memory (`default`) mode is being removed. Files go to n8n's default path `/home/node/.n8n/binaryData`, which is on the Longhorn PVC. They count against its 5Gi, and execution pruning cleans them up. `availableModes` is deliberately left unset: it renders `N8N_AVAILABLE_BINARY_DATA_MODES`, which n8n 2.41 flags as deprecated and no longer needed. |
| `taskRunners.mode: external` | `internal` mode is deprecated. The chart adds an `n8nio/runners` sidecar (same tag as n8n) that runs Code-node JS/Python in its own process, talking to the main container over localhost. |
| `N8N_UNVERIFIED_PACKAGES_ENABLED: "true"` | The default is changing to `false`. `true` keeps the current behaviour of installing any community node from the UI. Set it to `"false"` to allow only verified packages. |
| compression limits | The defaults are dropping to 256 MiB and 1000 zip entries. These keep today's values (2 GiB and 5000). |

**Runner auth token drift.** In external mode, the upstream chart builds the main/runner auth
tokens in `local-n8n-task-runners-secret` with a random value on every render, and it offers no
`existingSecret` option. It also stamps a `checksum/secret` annotation on the pod template. Left
alone, every Argo CD sync would rewrite the token and restart n8n. `n8n-as.yaml` therefore
ignores that Secret's `.data` and the Deployment's `checksum/secret` annotation. With
`RespectIgnoreDifferences=true`, the first-synced token stays in place. The token only
authenticates the sidecar to the main container inside one pod. If the Secret is ever deleted,
the next sync mints a new token and the pod picks it up on its next restart.

### Resources

```yaml
n8n:
  main:
    resources:
      requests: { cpu: 250m, memory: 512Mi }
      limits:   { cpu: 500m, memory: 1Gi }
```

The runner sidecar has its own budget (`taskRunners.external.resources`: 100m/256Mi requests,
200m/512Mi limits), below upstream's 2-CPU limit so it follows the 2× rule.

These are first guesses that follow the 2× rule. There is no usage data yet, so resize them
against real VictoriaMetrics numbers once n8n has run some workflows. Large Code-node workloads now hit the runner sidecar's limit, not the main container's.

### Metrics

`serviceMonitor.enabled: false` for now. Enabling it is enough to get n8n scraped, because
`victoria-metrics-operator` mirrors every `ServiceMonitor`. That needs the
`monitoring.coreos.com` CRDs to exist on hub.

# n8n

Fair-code workflow automation. Wrapper around the upstream
[community-charts n8n chart](https://artifacthub.io/packages/helm/community-charts/n8n)
(`1.24.43`, image `n8nio/n8n:2.41.6`).

- **Cluster:** `hub` only, gated on the `n8n: "true"` label in
  `helmcharts/argocd/templates/cluster/hub-cluster-secret.yaml`
  (ApplicationSet: `helmcharts/argocd-apps/templates/applicationsets/n8n-as.yaml`).
- **Namespace:** `n8n`, PodSecurity `restricted`. The upstream chart already ships pod- and
  container-level `securityContext` that satisfy it.
- **URL:** `https://n8n.workquark.org`, public, through hub's Cloudflare Tunnel.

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

### Public exposure: Cloudflare Tunnel → cilium-gateway → n8n

The request path is the same as `harbor.workquark.org`'s:

```
browser ─TLS─▶ Cloudflare edge ─tunnel c935e6a5-…─▶ cloudflared pods (ns cloudflared)
        ─HTTP:80─▶ cilium-gateway-cilium-gateway Service ─HTTPRoute n8n─▶ local-n8n:5678
```

Three pieces have to agree. All three live in `values/hub.yaml` files:

```yaml
httpRoute:
  annotations:
    external-dns.alpha.kubernetes.io/class: cloudflare
    external-dns.alpha.kubernetes.io/hostname: n8n.workquark.org
  hostnames:
    - n8n.workquark.org
  parentRefs:
    - { name: cilium-gateway, namespace: cilium-gateway, sectionName: http }
```

```yaml
cloudflared:
  ingress:
    - hostname: n8n.workquark.org
      service: http://cilium-gateway-cilium-gateway.cilium-gateway.svc.cluster.local:80
    - service: http_status:404
```

1. **DNS.** external-dns only handles routes that carry
   `external-dns.alpha.kubernetes.io/class: cloudflare` (its `annotationFilter`). It takes the
   record target from the Gateway's `external-dns.alpha.kubernetes.io/target` annotation, which
   `helmcharts/cilium-gateway/values/hub.yaml` sets to `c935e6a5-….cfargotunnel.com`. The result
   is a proxied CNAME for `n8n.workquark.org`. No `DNSEndpoint` is needed; that path is only for
   hostnames with no HTTPRoute, like `vault`.
2. **Tunnel ingress.** `helmcharts/cloudflared/values/hub.yaml` must list the hostname, because
   its rules are first-match and end in `http_status:404`. Without the rule, DNS resolves but
   every request is a Cloudflare-side 404. The rule targets the Gateway Service, not n8n's
   Service, so the HTTPRoute still decides the backend.
3. **Route.** The route attaches to the plaintext `http` listener only. TLS is terminated at
   Cloudflare, and cloudflared talks plain HTTP to the gateway. The `https` listener carries the
   self-signed `*.home.arpa` certificate and is irrelevant here.

> ⚠️ **Second connector.** `helmcharts/cloudflared/README.md` documents a cloudflared process
> on the `pve01` CT registered against the same tunnel ID, with its own local `config.yml`.
> If it is connected, it needs the same `n8n.workquark.org` rule by hand. Otherwise, requests
> Cloudflare routes to it return 404 intermittently while every pod looks healthy.

The upstream chart only knows `Ingress`, so the route is a wrapper template
(`templates/httproute.yaml`) that points at the chart's Service on port 5678. The template
recomputes the upstream `n8n.fullname` logic: when the release name already contains `n8n`
(it is `local-n8n` on hub), the Service is just the release name, not `<release>-n8n`. The first
version hard-coded `<release>-n8n`, and the route failed with `BackendNotFound`. The base
`hostnames: []` is deliberately empty and the template `required`s it, so a missing overlay
fails loudly instead of creating a route that matches nothing. `backendRefs` spells out `group`,
`kind` and `weight` so that the API server's defaults don't show up as Argo CD drift.

The instance used to be served on `n8n.home.arpa` (LAN only, via a CoreDNS pin to
`192.168.7.10`). That hostname and its CoreDNS record were removed when it moved to
`workquark.org`, so n8n has exactly one base URL.

### Public URLs

```yaml
n8n:
  main:
    editorBaseUrl: https://n8n.workquark.org
    extraEnvVars:
      N8N_PROXY_HOPS: "1"
      N8N_WEBHOOK_URL: https://n8n.workquark.org/
```

Without a webhook base URL, n8n shows webhook and OAuth callback URLs as
`http://localhost:5678/`, which no external caller can reach. It is set as `N8N_WEBHOOK_URL`
through `extraEnvVars`, **not** the chart's `webhook.url`, which renders the deprecated
`WEBHOOK_URL`. `N8N_WEBHOOK_URL` covers both test and production webhooks, and is what third-party
services get as callback URLs. These must match the public hostname. `N8N_PROXY_HOPS: "1"`
makes n8n trust the `X-Forwarded-*` headers from the proxy in front of it. Cloudflare redirects
nothing by itself, so always use `https://`. n8n's session cookie is `Secure`, and over plain
HTTP the login loops.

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

### Execution progress is saved after every node

```yaml
n8n:
  main:
    extraEnvVars:
      EXECUTIONS_DATA_SAVE_ON_PROGRESS: "true"
```

By default n8n writes execution data only when a run finishes. With this on, it saves after
every node, so an execution interrupted by a crash or a pod restart (the `Recreate` strategy
kills the old pod during every rollout) still shows how far it got and each node's output.
The cost is one SQLite write per node per execution, which is negligible at this workload.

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

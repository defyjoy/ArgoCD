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
- **Topology:** queue mode. One main pod (editor, triggers), two workers (run executions),
  two webhook pods (production webhooks and forms), Valkey for the job queue, and the
  shared Patroni Postgres on Proxmox (`192.168.1.120`, see `proxmox-talos/docs/postgresql/`).

Upstream values nest under the `n8n:` key, and the
[valkey-helm](https://github.com/valkey-io/valkey-helm) chart's (`1.0.0`, image
`valkey/valkey:9.1.3`) under `valkey:`. Wrapper-owned values (`domain`, `httpRoute`,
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

### Database and Valkey connection details come from Vault

```yaml
externalSecrets:
  database:
    envTargetName: n8n-db-env
    credentialsTargetName: n8n-db-credentials

n8n:
  externalPostgresql:
    host: ""
    port: 0
    database: ""
    username: n8n
    existingSecret: n8n-db-credentials
    existingSecretPasswordKey: postgres-password
  externalRedis:
    existingSecret: n8n-db-credentials
    existingPasswordKey: redis-password
  main:
    extraSecretNamesForEnvFrom:
      - n8n-db-env
```

All three ExternalSecrets spell `refreshInterval: 1h0m0s`, not `1h`. The External Secrets
controller rewrites the field to Go's canonical duration and takes field ownership of it. Argo
CD then compares `1h` with `1h0m0s` and shows the ExternalSecret OutOfSync forever, even though
it is `SecretSynced`.

`templates/database-externalsecret.yaml` builds two Secrets from the same `kv/hub/n8n` object,
one named property per entry (`spec.data`, never `dataFrom`):

| Secret | Keys | Consumed as |
|---|---|---|
| `n8n-db-env` | `DB_POSTGRESDB_HOST`, `DB_POSTGRESDB_PORT`, `DB_POSTGRESDB_DATABASE` ← `postgres-host`, `postgres-port`, `postgres-database` | `envFrom` on main, worker and webhook |
| `n8n-db-credentials` | `postgres-password`, `redis-password` | n8n's `existingSecret` refs, and Valkey's `auth.usersExistingSecret` |

The connection target lives in Vault, not in a values file, so the chart values are deliberately
empty or `0`. The upstream chart **always** writes `DB_POSTGRESDB_HOST`/`PORT`/`DATABASE` into
its `database-configmap`, even when empty, but every pod lists `extraSecretNamesForEnvFrom`
after that ConfigMap, and with duplicate `envFrom` keys Kubernetes keeps the last source. The
chart never renders those three as a literal `env` entry, which would beat `envFrom`. The
username *is* rendered as a literal `env`, so it cannot come from Vault and stays a chart value.
A missing Secret leaves the pods in `CreateContainerConfigError`, not on an empty host.

The port is `0` rather than `""` because the upstream schema wants an integer.

Seed or check the six fields (always `patch`; `put` replaces the object and drops
`encryption-key`):

```bash
bao kv patch kv/hub/n8n postgres-host=192.168.1.120 postgres-port=5432 postgres-database=n8n
bao kv patch kv/hub/n8n redis-password="$(openssl rand -hex 24)"
```

The Postgres role is created on the Patroni leader, with the password read straight from Vault
so the two copies cannot drift. A shell-quoted password with `$` or `!` in it produced
`password authentication failed` on the first attempt:

```bash
PW=$(bao kv get -field=postgres-password kv/hub/n8n)
psql "host=192.168.1.120 user=postgres sslmode=require" -v pw="$PW" <<'SQL'
SELECT 'CREATE ROLE n8n LOGIN' WHERE NOT EXISTS (SELECT FROM pg_roles WHERE rolname='n8n')\gexec
ALTER ROLE n8n WITH LOGIN PASSWORD :'pw';
SELECT 'CREATE DATABASE n8n OWNER n8n' WHERE NOT EXISTS (SELECT FROM pg_database WHERE datname='n8n')\gexec
SQL
```

Patroni's `pg_hba` already admits `192.168.0.0/16` (hub's nodes are `192.168.6.x`). TLS uses the
snakeoil certificate, hence `db.postgresdb.ssl.enabled: true` plus
`DB_POSTGRESDB_SSL_REJECT_UNAUTHORIZED: "false"`, the equivalent of `sslmode=require`.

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
(`templates/httproute.yaml`) that points at the chart's Service on port 5678.

In queue mode the chart sets `N8N_DISABLE_PRODUCTION_MAIN_PROCESS=true`, so the main pod stops
serving production webhooks. The route therefore sends these prefixes to `local-n8n-webhook`
and everything else (editor, REST, `/webhook-test`, `/form-test`) to main:

```yaml
httpRoute:
  webhookPaths:
    - /webhook
    - /webhook-waiting
    - /form
    - /form-waiting
    - /mcp
```

The list mirrors what n8n 2.41's `abstract-server.js` registers when production webhooks are
enabled. Gateway API `PathPrefix` matches whole path segments, so `/webhook` does not catch
`/webhook-test`. The webhook rule is only rendered when `n8n.webhook.mode` is `queue`. The template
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
  worker:
    extraEnvVars:
      N8N_WEBHOOK_URL: https://n8n.workquark.org/
  webhook:
    extraEnvVars:
      N8N_WEBHOOK_URL: https://n8n.workquark.org/
```

**Every env var is repeated under `main`, `worker` and `webhook`.** The upstream templates use
`default .Values.extraEnvVars .Values.<role>.extraEnvVars`, so a role's map *replaces* the
top-level one instead of merging with it, and the top-level key is deprecated anyway. A setting
added to only one role silently misses the others. Workers execute the nodes, so execution and
node settings matter most there.

Without a webhook base URL, n8n shows webhook and OAuth callback URLs as
`http://localhost:5678/`, which no external caller can reach. It is set as `N8N_WEBHOOK_URL`
through `extraEnvVars`, **not** the chart's `webhook.url`, which renders the deprecated
`WEBHOOK_URL`. `N8N_WEBHOOK_URL` covers both test and production webhooks, and is what third-party
services get as callback URLs. These must match the public hostname. `N8N_PROXY_HOPS: "1"`
makes n8n trust the `X-Forwarded-*` headers from the proxy in front of it. Cloudflare redirects
nothing by itself, so always use `https://`. n8n's session cookie is `Secure`, and over plain
HTTP the login loops.

### Queue mode: Postgres, Valkey, workers and webhook pods

```yaml
n8n:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  db:
    type: postgresdb
  redis:
    enabled: false
  externalRedis:
    host: local-n8n-valkey
    port: 6379
    existingSecret: n8n-db-credentials
    existingPasswordKey: redis-password
  main:
    forceToUseStatefulset: true
    persistence:
      enabled: true
      storageClass: longhorn
      accessMode: ReadWriteOnce
      size: 1Gi
  worker:
    mode: queue
    count: 2
  webhook:
    mode: queue
    count: 2
    mcp:
      enabled: false
```

n8n used to run as one pod on SQLite, which cannot scale: the database file sat on an RWO
Longhorn PVC, and a second pod would either hang on the attach or open the same SQLite file from
two processes. Two copies of the *main* process are an Enterprise feature (multi-main), so the
free way to scale is queue mode: main enqueues executions in Valkey, and workers run them.

**Rollouts start new pods before removing old ones, except for main.** The upstream chart has a
single `strategy` shared by every Deployment. Workers and webhook pods are stateless and safe to
surge, so it is `maxSurge: 1, maxUnavailable: 0`. Main must not overlap with itself: two mains
both activate schedule and polling triggers (the Gmail trigger, for example), so every trigger
would fire twice during a rollout. `forceToUseStatefulset: true` takes main out of the shared
Deployment strategy. A one-replica StatefulSet's `RollingUpdate` deletes the old pod before it
starts the new one, which gives `Recreate` semantics, and its `volumeClaimTemplates` keep the
RWO volume attached to one pod. Expect a few seconds of editor downtime per rollout; production
webhooks keep being served by the webhook pods.

Main's 1Gi volume (`node-modules-local-n8n-0`) only holds `/home/node/.n8n`: the key check
file, event logs, and community nodes installed from the UI. Workflows, credentials, executions
and binary data are all in Postgres.

### Valkey is the queue, not a store

```yaml
valkey:
  auth:
    enabled: true
    usersExistingSecret: n8n-db-credentials
    aclUsers:
      default:
        permissions: "~* &* +@all"
        passwordKey: redis-password
  persistence:
    enabled: false
```

The queue runs on the upstream `valkey-helm` chart, a second dependency of this wrapper, and
not on the n8n chart's bundled Bitnami Redis. That subchart only ships `bitnamilegacy/redis`,
frozen in August 2025 with no security updates, and it renders the image as `:latest`.
`n8n.redis.enabled: false` turns it off, and `externalRedis.host` points n8n at the Valkey
Service. Valkey speaks the Redis protocol, so n8n's Bull queue needs nothing else.

Auth is on because a passwordless Valkey would accept any pod in the cluster. Valkey's chart
warns that with ACLs enabled, the `default` user **must** be defined, or clients connect without
credentials. n8n connects as `default` (it sends no username), so that user gets full
permissions and its password is the `redis-password` key of `n8n-db-credentials`. The init
script reads it from the mounted Secret file, so the password never appears in the pod spec.

Persistence is off: a Valkey restart drops jobs that are queued or running at that moment.
Their executions stay in Postgres and show as failed or crashed. Valkey stays on the chart's
default `Recreate` strategy, the exception to new-before-old. With no shared storage, a surged
second Valkey would be a separate empty queue behind the same Service, and n8n would split
jobs between the two. For a queue that survives pod loss, the chart offers
`replica.enabled` with Sentinel (Valkey 9+). That is not worth three extra pods here.

The chart also renders a `helm.sh/hook: test` Pod. Argo CD treats any `helm.sh/hook` object as
a hook and has no mapping for `test`, so it is never applied.

The MCP webhook Deployment is on by default upstream. It is disabled because nothing here uses
MCP triggers, and it would need the same env and Secret wiring as the other roles.

### Settings pinned ahead of n8n deprecations

n8n 2.41 logs deprecation warnings for these settings. Each one is set explicitly so a future n8n
upgrade cannot change behaviour silently.

```yaml
n8n:
  taskRunners:
    mode: external
  main:
    extraEnvVars:
      N8N_DEFAULT_BINARY_DATA_MODE: database
      N8N_UNVERIFIED_PACKAGES_ENABLED: "true"
      N8N_COMPRESSION_NODE_MAX_DECOMPRESSED_SIZE_BYTES: "2147483648"
      N8N_COMPRESSION_NODE_MAX_ZIP_ENTRIES: "5000"
```

| Setting | Why |
|---|---|
| `N8N_DEFAULT_BINARY_DATA_MODE: database` | In-memory (`default`) mode is being removed, and `filesystem` does not work across pods: a worker would write a file the main pod cannot read. n8n 2.41 itself defaults to `database` in queue mode (`binary-data.config.js`, 512 MiB per-file cap), storing files in Postgres. It is set explicitly as a role `extraEnvVars` entry because the upstream schema only allows `default`/`filesystem`/`s3` for `binaryData.mode`. That value stays `filesystem` and is overridden, since a literal `env` beats the `binary-data-configmap`. `availableModes` stays unset: it renders `N8N_AVAILABLE_BINARY_DATA_MODES`, which n8n 2.41 flags as deprecated. |
| `taskRunners.mode: external` | `internal` mode is deprecated. The chart adds an `n8nio/runners` sidecar (same tag as n8n) to each worker pod. It runs Code-node JS/Python in its own process, talking to the worker container over localhost. Main has no sidecar in queue mode, because manual executions are offloaded to workers too (`OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS`). |
| `N8N_UNVERIFIED_PACKAGES_ENABLED: "true"` | The default is changing to `false`. `true` keeps the current behaviour of installing any community node from the UI. Set it to `"false"` to allow only verified packages. |
| compression limits | The defaults are dropping to 256 MiB and 1000 zip entries. These keep today's values (2 GiB and 5000). |

**Runner auth token drift.** In external mode, the upstream chart builds the main/runner auth
tokens in `local-n8n-task-runners-secret` with a random value on every render, and it offers no
`existingSecret` option. It also stamps a `checksum/secret` annotation on the pod template. Left
alone, every Argo CD sync would rewrite the token and restart n8n. `n8n-as.yaml` therefore
ignores that Secret's `.data` and the `checksum/secret` annotation on the two workloads that
carry it, the `local-n8n` StatefulSet and the `local-n8n-worker` Deployment. Add any new
workload that gains the annotation, or it restarts on every sync.

**The Application uses server-side diff** (`argocd.argoproj.io/compare-options:
ServerSideDiff=true` in `n8n-as.yaml`). With the default client-side diff, the main
StatefulSet stayed OutOfSync after every successful sync. The API server adds `apiVersion`,
`kind`, `volumeMode` and `status: {phase: Pending}` to each `volumeClaimTemplates` entry. That
list has no merge key, so Argo CD compares it wholesale and it never matches the rendered
template. A server-side diff is an SSA dry run, so it reports only what a sync would actually
change. Checked on 2026-11-28: the only remaining difference was the already-ignored
`checksum/secret`. With
`RespectIgnoreDifferences=true`, the first-synced token stays in place. The token only
authenticates the sidecar to its n8n container inside one pod. If the Secret is ever deleted,
the next sync mints a new token and the pod picks it up on its next restart.

### Execution progress is saved after every node

```yaml
n8n:
  worker:
    extraEnvVars:
      EXECUTIONS_DATA_SAVE_ON_PROGRESS: "true"
```

By default n8n writes execution data only when a run finishes. With this on, it saves after
every node, so an execution interrupted by a crash, a worker restart or a Valkey restart still
shows how far it got and each node's output. The setting matters on workers, which run the
executions. It is set on every role (see *Public URLs*). The cost is one Postgres write per
node per execution, which is negligible at this workload.

### Resources

```yaml
n8n:
  main:
    resources:
      requests: { cpu: 250m, memory: 512Mi }
      limits:   { cpu: 500m, memory: 1Gi }
```

```yaml
n8n:
  worker:
    resources:
      requests: { cpu: 250m, memory: 512Mi }
      limits:   { cpu: 500m, memory: 1Gi }
  webhook:
    resources:
      requests: { cpu: 250m, memory: 256Mi }
      limits:   { cpu: 500m, memory: 512Mi }
valkey:
  resources:
    requests: { cpu: 50m, memory: 64Mi }
    limits:   { cpu: 100m, memory: 128Mi }
  initResources:
    requests: { cpu: 10m, memory: 16Mi }
    limits:   { cpu: 20m, memory: 32Mi }
```

Workers get main's old budget because they now do the work. Webhook pods only receive requests
and enqueue them, but they boot the full n8n process, which includes the database migration
lock and instance registration.

**Webhook pods were first sized at 100m/200m and never became Ready (2026-11-28).** n8n
pinned the 200m limit during start-up, so `/healthz` missed the upstream 1-second probe timeout.
The upstream startup probe is only `ps aux | grep n8n`. It passes as soon as the process exists,
so liveness began immediately and killed each pod about 30 s in, before it ever listened.
The fix is a CPU budget matching workers, plus real HTTP probes:

```yaml
n8n:
  webhook:
    startupProbe:
      exec: null
      httpGet: { path: /healthz, port: http }
      periodSeconds: 5
      timeoutSeconds: 3
      failureThreshold: 36
    livenessProbe:
      httpGet: { path: /healthz, port: http }
      timeoutSeconds: 5
    readinessProbe:
      httpGet: { path: /healthz/readiness, port: http }
      timeoutSeconds: 5
```

`exec: null` matters. Helm merges maps, so without it the probe has both the upstream `exec`
and `httpGet`, which the API server rejects (`may not specify more than 1 handler type`). The
startup probe allows 10 s + 36 × 5 s = 190 s to boot. The runner sidecar has its own budget (`taskRunners.external.resources`: 100m/256Mi requests,
200m/512Mi limits), below upstream's 2-CPU limit so it follows the 2× rule.

These are first guesses that follow the 2× rule. There is no usage data yet, so resize them
against real VictoriaMetrics numbers once n8n has run some workflows. Large Code-node workloads now hit the runner sidecar's limit, not the main container's.

### Metrics

`serviceMonitor.enabled: false` for now. Enabling it is enough to get n8n scraped, because
`victoria-metrics-operator` mirrors every `ServiceMonitor`. That needs the
`monitoring.coreos.com` CRDs to exist on hub.

## Migrating from SQLite (one-off, 2026-11)

`export:entities` / `import:entities` (n8n 2.41) copy the whole database, including the owner
account, projects, workflows, credentials (still encrypted, so the same `encryption-key` is
required), tags and variables. Execution history is skipped by default.

1. **Before merging**, export from the old SQLite pod and keep a copy off-cluster. The old
   `local-n8n-main-persistence` PVC is pruned by the sync and its Longhorn reclaim policy is
   `Delete`:
   ```bash
   kubectl exec -n n8n deploy/local-n8n -c n8n-main -- n8n export:entities --outputDir=/home/node/.n8n/export
   P=$(kubectl get pod -n n8n -l app.kubernetes.io/name=n8n -o jsonpath='{.items[0].metadata.name}')
   kubectl cp -n n8n -c n8n-main "$P":/home/node/.n8n ./n8n-sqlite-backup
   ls ./n8n-sqlite-backup/export
   ```
2. **Merge**, then go straight to step 3. Until the import runs, the public editor shows n8n's
   "set up owner account" page on an empty database. `--truncateTables` removes anything
   created there in the meantime. Argo CD creates the queue-mode workloads against the empty `n8n` database (n8n
   runs its migrations on first start), then prunes the old Deployment and PVC (`PruneLast`).
3. **Import** into the new main pod, then restart everything so no process keeps cached state:
   ```bash
   kubectl cp -n n8n -c n8n-main ./n8n-sqlite-backup/export local-n8n-0:/home/node/.n8n/export
   kubectl exec -n n8n local-n8n-0 -c n8n-main -- n8n import:entities --inputDir=/home/node/.n8n/export --truncateTables
   kubectl rollout restart -n n8n statefulset/local-n8n deploy/local-n8n-worker deploy/local-n8n-webhook
   ```
4. Log in with the old owner account, reactivate workflows if needed, and re-run each Google
   OAuth credential's test.

Rollback is `git revert` plus copying `n8n-sqlite-backup/database.sqlite` back into the
recreated PVC.

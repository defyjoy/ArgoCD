# healthchecks

[Healthchecks](https://github.com/healthchecks/healthchecks) monitors cron jobs and scheduled
tasks. A job pings a URL when it runs, and Healthchecks sends an alert when a ping is late or
missing. This chart wraps the
[k8s-at-home healthchecks chart](https://artifacthub.io/packages/helm/k8s-at-home/healthchecks)
(`1.0.1`, on the k8s-at-home `common` library `1.0.0`) and runs the official image
`healthchecks/healthchecks:v5.0.3`, not the chart's default image.

- **Cluster:** `hub` only. It is gated on the `healthchecks: "true"` label in
  `helmcharts/argocd/templates/cluster/hub-cluster-secret.yaml`. The ApplicationSet is
  `helmcharts/argocd-apps/templates/applicationsets/healthchecks-as.yaml`.
- **Namespace:** `healthchecks`, PodSecurity `restricted`.
- **URL:** `https://healthchecks.workquark.org`. It is public, routed through hub's Cloudflare
  Tunnel (`helmcharts/cloudflared/values/hub.yaml`) to the Cilium Gateway.
- **Storage:** SQLite on a 1Gi Longhorn PVC (`healthchecks-data`). There is a single replica,
  so the Deployment uses `Recreate`.

Upstream values nest under the `healthchecks:` key. Wrapper-owned values (`httpRoute`,
`externalSecrets`) live at the top level.

The k8s-at-home project is archived and this chart dates from 2021. It is used only as a thin
Deployment/Service/PVC template. The `app.kubernetes.io/version: "1.19.0"` label on its
resources comes from that chart's `appVersion` and does not describe the image that runs.

## Configuration

### The official image, not linuxserver

```yaml
healthchecks:
  image:
    repository: healthchecks/healthchecks
    tag: v5.0.3
```

The chart defaults to `linuxserver/healthchecks:v1.19.0-ls79`. That image starts as root under
s6-overlay, so the `restricted` PodSecurity policy rejects it, and it is several major versions
behind. The official image runs as `hc` (UID/GID 999). The pod's `securityContext` pins that UID
so that `runAsNonRoot` can be verified, and sets `fsGroup: 999` so the PVC mounted at `/data` is
writable:

```yaml
healthchecks:
  podSecurityContext:
    runAsNonRoot: true
    runAsUser: 999
    runAsGroup: 999
    fsGroup: 999
    seccompProfile:
      type: RuntimeDefault
  securityContext:
    allowPrivilegeEscalation: false
    capabilities:
      drop:
        - ALL
```

### linuxserver-only defaults are removed

The upstream chart ships `REGENERATE_SETTINGS`, `SUPERUSER_EMAIL` and a literal
`SUPERUSER_PASSWORD: myVeryStrongPassword`. Helm merges maps, so these would reach the pod
unless they are set to `null`. The official image ignores them, and a committed password must
never render in any case:

```yaml
healthchecks:
  env:
    REGENERATE_SETTINGS: null
    SUPERUSER_EMAIL: null
    SUPERUSER_PASSWORD: null
```

### Safe defaults for a public instance

The official image defaults to `DEBUG=True` and `REGISTRATION_OPEN=True`. Either default on a
public hostname would leak stack traces or let anyone sign up, so both are turned off:

```yaml
healthchecks:
  env:
    DEBUG: "False"
    REGISTRATION_OPEN: "False"
```

`ALLOWED_HOSTS` is derived from `SITE_ROOT` (set per cluster in `values/hub.yaml`). The probes
are the common library's TCP probes. An HTTP probe would send the pod IP as `Host`, and Django
would answer it with a 400.

### TLS ends at Cloudflare

```yaml
healthchecks:
  env:
    SECURE_PROXY_SSL_HEADER: HTTP_X_FORWARDED_PROTO,https
```

The browser talks HTTPS to Cloudflare, and the pod receives plain HTTP from the gateway. Django
compares the browser's `Origin` (`https://...`) with the scheme it thinks the request used. When
those differ, it rejects every form POST, login included, with "CSRF verification failed".

`SECURE_PROXY_SSL_HEADER` alone is not enough on hub. The Cilium Gateway's Envoy acts as the edge
proxy and rewrites `X-Forwarded-Proto` to the scheme of its own connection, which is `http` from
cloudflared. The first deploy hit exactly this: every `POST /accounts/login/` returned 403.

The fix that does not depend on any header is to trust the public origin. Healthchecks imports
`hc/local_settings.py` when it exists, so the chart mounts one from the ConfigMap
`healthchecks-local-settings` (`templates/local-settings-configmap.yaml`):

```python
CSRF_TRUSTED_ORIGINS = [os.environ["SITE_ROOT"].removesuffix("/")]
```

```yaml
healthchecks:
  additionalVolumes:
    - name: local-settings
      configMap:
        name: healthchecks-local-settings
  additionalVolumeMounts:
    - name: local-settings
      mountPath: /opt/healthchecks/hc/local_settings.py
      subPath: local_settings.py
      readOnly: true
```

It reads `SITE_ROOT`, so the trusted origin follows the per-cluster hostname. A `subPath` mount
does not pick up ConfigMap edits, so after changing the file run
`kubectl -n healthchecks rollout restart deploy/healthchecks`.

### SECRET_KEY comes from Vault

```yaml
externalSecrets:
  vaultPath: hub/healthchecks
```

The ExternalSecret `healthchecks-env` copies the single property `secret-key` into the env var
`SECRET_KEY`, which the pod receives through `envFrom`. Seed it before the first sync, because
External Secrets fails the whole ExternalSecret when the key is missing:

```bash
vault kv put kv/hub/healthchecks secret-key="$(openssl rand -base64 48)"
```

Adjust the mount if `hub/healthchecks` resolves under a different KV mount in
`vault-secretstore`. Any further secret, such as SMTP credentials (`EMAIL_HOST_PASSWORD`) or
integration tokens, belongs in that same Vault object as another `data` entry in
`templates/externalsecret.yaml`, never in `env`.

### First login

Registration is closed, so create the first account in the pod:

```bash
kubectl -n healthchecks exec -it deploy/healthchecks -- ./manage.py createsuperuser
```

### Not configured yet

- **Email:** no `EMAIL_HOST` is set, so email alerts and sign-in links do not send. Use another
  integration (Telegram, Slack, webhooks), or add SMTP settings.
- **Sizing:** requests of `100m`/`256Mi` (limits 2×) are a starting guess. Re-measure them
  against real usage in VictoriaMetrics.
- **Postgres:** SQLite on one PVC caps this at one replica. To scale out, set `DB: postgres` with
  `DB_HOST`/`DB_NAME`/`DB_USER` and put `DB_PASSWORD` in Vault, the same way n8n uses Patroni.

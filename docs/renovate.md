# Runbook: Monitor Outdated Helm Charts with Renovate

A step-by-step procedure for setting up [Renovate](https://docs.renovatebot.com/) on this repo so
that every outdated upstream chart, pinned image and the Gateway API CRD bundle shows up in one
place, and so that upgrades arrive as reviewable PRs.

- **Merging a Renovate PR deploys it.** Argo CD syncs `main` with `automated.selfHeal: true`, so
  there is no separate release step between "merged" and "running on hub". Renovate is set to
  **monitoring only** (one dashboard issue, PRs on request) and automerge stays **off**.
- **Renovate runs as the hosted Mend GitHub App.** `defyjoy/ArgoCD` is public, so the app is
  free. Nothing runs in this repo's CI, and there is no `.github/` directory to maintain.

| Fact | Value |
|---|---|
| Config file | `renovate.json` (repo root) |
| Runner | Mend Renovate GitHub App, scoped to `defyjoy/ArgoCD` only |
| Where to look | The **Dependency Dashboard** issue on `defyjoy/ArgoCD` |
| Schedule | Mondays before 09:00 `Asia/Kolkata` |
| Chart updates | Built-in `helmv3` manager: `helmcharts/*/Chart.yaml` + `Chart.lock` |
| Image updates | Built-in `helm-values` manager: `repository:`/`tag:` pairs in values files |
| Gateway API | Regex custom manager → `github-releases` `kubernetes-sigs/gateway-api` |

---

## What Renovate tracks here

| Chart | Upstream dependency | Tracked by |
|---|---|---|
| `airflow`, `argo-events`, `argo-workflows`, `argocd`, `cert-manager`, `cilium`, `cloudflared`, `cluster-api`, `external-dns`, `external-secrets`, `harbor`, `healthchecks`, `longhorn`, `n8n` | `dependencies:` in `Chart.yaml` | `helmv3`, automatic |
| `gateway-api-crds` | Vendored `experimental-install.yaml`, version in `appVersion` | regex custom manager |
| `cilium-gateway`, `argocd-apps` | none (in-house charts) | not tracked |

Why each piece matters:

- **`Chart.lock` is committed for all 14 wrapper charts.** Renovate regenerates it in the same PR as
  the `Chart.yaml` bump. `helmcharts/**/charts/*.tgz` is gitignored, and Argo CD builds
  dependencies itself, so there is nothing else to update.
- **Only `argocd` keeps its own chart `version` equal to upstream** (`version: 10.20.0`,
  `appVersion: "3.6.3"`). The other 13 wrapper charts version independently (`0.1.x`). Renovate
  only bumps the `dependencies[].version` line, which is correct for those 13. For `argocd`, the
  PR body reminds you to bump the wrapper too.
- **`v1.5.1` for Gateway API is written in four places:** `helmcharts/gateway-api-crds/Chart.yaml`
  (`appVersion`), `Taskfile.yml` (`GATEWAY_API_VERSION`), and `taskfiles/argocd.yaml` (the var and
  the `task install-gateway-api-crds GATEWAY_API_VERSION=…` hint). The regex manager keeps all four
  in step. It **cannot** re-download the manifest itself (see [Step 6](#6-handle-a-gateway-api-pr)).
- **Image tags pinned in values files override the chart's default image.** `cert-manager` pins
  `quay.io/jetstack/cert-manager-controller` `v1.19.1` alongside chart `1.19.1`, so the two are
  grouped into one PR. If they were bumped separately, the controller and chart could drift apart.

---

## Prerequisites

- Admin on the `defyjoy/ArgoCD` GitHub repo (to install the app).
- Node.js with `npx` (only to validate the config locally).

---

## 1. Add `renovate.json`

Create `renovate.json` at the repo root:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["config:recommended"],
  "dependencyDashboardApproval": true,
  "timezone": "Asia/Kolkata",
  "schedule": ["before 9am on monday"],
  "labels": ["renovate"],
  "packageRules": [
    {
      "matchFileNames": ["helmcharts/cert-manager/**"],
      "groupName": "cert-manager"
    },
    {
      "matchFileNames": ["helmcharts/argocd/Chart.yaml"],
      "prBodyNotes": ["Also bump this chart's own `version` to match upstream and `appVersion` to the new Argo CD release."]
    }
  ],
  "customManagers": [
    {
      "customType": "regex",
      "description": "Gateway API CRD bundle version",
      "managerFilePatterns": [
        "/^helmcharts/gateway-api-crds/Chart\\.yaml$/",
        "/^Taskfile\\.yml$/",
        "/^taskfiles/argocd\\.yaml$/"
      ],
      "matchStrings": [
        "appVersion: \"(?<currentValue>v[\\d.]+)\"",
        "GATEWAY_API_VERSION[:=] ?(?<currentValue>v[\\d.]+)"
      ],
      "depNameTemplate": "kubernetes-sigs/gateway-api",
      "datasourceTemplate": "github-releases"
    }
  ]
}
```

What each setting is for:

- **`dependencyDashboardApproval: true`** is the monitoring switch. Renovate lists every available
  update in the Dependency Dashboard issue but opens **no PR** until you tick that update's box.
  Without it, the first run opens a PR for every outdated chart at once.
- **`schedule`** batches the noise into one weekly window. Ticking a box on the dashboard bypasses
  the schedule, so an urgent bump is never held back.
- **The `GATEWAY_API_VERSION[:=] ?` pattern** matches both `GATEWAY_API_VERSION: v1.5.1` (Taskfile
  vars) and `GATEWAY_API_VERSION=v1.5.1` (the CLI hint). It does **not** match
  `GATEWAY_API_VERSION: "{{.GATEWAY_API_VERSION}}"` because that value doesn't start with `v`.
  Keep it that way, or Renovate will try to "update" a template expression.

## 2. Validate the config locally

```bash
npx --yes --package renovate@latest -- renovate-config-validator
```

Expected: `Validating renovate.json` → `Config validated successfully`.

- **Pin `@latest`.** A bare `renovate` can resolve to a stale copy in the npx cache (v37 here),
  which rejects `managerFilePatterns`, the current name for the old `fileMatch` option.
- **Pass no file argument.** With an explicit file path, the validator checks the file as a
  *global* (self-hosted) config instead of a repo config.

Fix any error before committing, because an invalid
config makes Renovate open a "config error" issue and stop.

## 3. Commit and push

```bash
git checkout -b chore/renovate
git add renovate.json docs/renovate.md
git commit -m "chore(renovate): monitor helm chart, image and Gateway API versions"
git push -u origin chore/renovate
gh pr create --fill
```

Merge it. `renovate.json` isn't under `helmcharts/`, so Argo CD ignores it, and this PR changes
nothing on the cluster.

**If the app was installed first** and has already opened its *"chore: Configure Renovate"*
onboarding PR (branch `renovate/configure`), don't open a second PR. Commit this `renovate.json`
onto that branch, replacing its generic one, and merge the onboarding PR instead:

```bash
git fetch origin renovate/configure
git checkout renovate/configure
# replace renovate.json with the Step 1 config, then:
git add renovate.json docs/renovate.md
git commit -m "chore(renovate): monitor helm chart, image and Gateway API versions"
git push
```

Renovate re-runs on the push and rewrites the PR description to reflect the new config. Check that
its *What to Expect* section now says PRs need dashboard approval before you merge.

## 4. Install the Renovate GitHub App

Do this **after** Step 3's PR is merged. If the app finds no `renovate.json` on `main`, it opens
its own "Configure Renovate" onboarding PR with a generic config. You would then have to close
that PR or reconcile it with this one.

GitHub Apps can only be installed through the web UI. `gh` has no command for it.

### 4.1 Install the app on the repo

1. Sign in to GitHub as `defyjoy`, the owner of the repo.
2. Open <https://github.com/apps/renovate>. This is the official app, published by **Mend**.
   Check the publisher before installing, because look-alike apps exist.
3. Click **Install**. If Renovate is already installed on the account, this button reads
   **Configure** instead; click it and skip to step 5.
4. When asked *"Where do you want to install Renovate?"*, choose the **`defyjoy`** account.
5. Under **Repository access**, select **Only select repositories**. Then open the
   **Select repositories** dropdown and pick **`defyjoy/ArgoCD`**.
   Don't choose *All repositories*: Renovate would then onboard every repo on the account.
6. Review the permissions it asks for. It needs read and write on **contents** (to push update
   branches), **pull requests** and **issues** (for the dashboard), plus read on metadata. All of
   these are required for it to work.
7. Click **Install** (or **Save** if you came in through *Configure*).

### 4.2 Finish the Mend sign-up

After installing, GitHub redirects you to the **Mend Developer Portal**
(<https://developer.mend.io>):

1. Click **Sign in with GitHub** and authorize the Mend app when GitHub asks.
2. If you're asked to choose a product, choose the free **Renovate** option (it may be labelled
   *Renovate Only*), not Mend's paid application security product.
3. When asked for the scan mode, choose **Scan and alert**. On the Renovate-only path, the same
   choice may be labelled **Interactive** instead.
   - **Scan only** (or *Silent*) runs Renovate as `dryRun=lookup`. It finds updates but creates
     **no issues and no PRs**, so the Dependency Dashboard this runbook relies on never appears.
   - **Scan and alert** lets Renovate open issues and PRs. `dependencyDashboardApproval: true` in
     `renovate.json` still holds every PR until you tick it on the dashboard, so this does not
     cause a PR flood.
   - If you've already picked Scan only, switch the repo to interactive in the Mend portal's repo
     settings. If you can't find that setting, users report that adding `"mode": "full"` to
     `renovate.json` overrides silent mode for this repo.
4. Accept the terms. You now land on the `defyjoy` organisation page, which should list
   `defyjoy/ArgoCD`.

### 4.3 Verify the installation

On GitHub, open **`defyjoy/ArgoCD` → Settings → Integrations → GitHub Apps**. **Renovate** should
be listed. Alternatively, open **your profile → Settings → Applications → Installed GitHub Apps →
Renovate → Configure**, which is also where you'd change the repo selection or uninstall it later.

### 4.4 Wait for the first run

`renovate.json` already exists on `main`, so Renovate **skips its onboarding PR** and goes
straight to a first run. Within a few minutes, you should see:

- a **Dependency Dashboard** issue on `defyjoy/ArgoCD` (Issues tab, labelled `renovate`), and
- a run log on <https://developer.mend.io> → `defyjoy` → `ArgoCD` → **Jobs**.

If nothing appears after about 15 minutes, open the repo on the Mend portal and check its latest
job log. The cause is almost always a config error (see [Troubleshooting](#troubleshooting)) or the
repo not being selected in 4.1.

To make Renovate run again at any time (for example, after changing `renovate.json`), tick
*"Check this box to trigger a request for Renovate to run again on this repository"* at the bottom
of the Dependency Dashboard issue.

## 5. Read the Dependency Dashboard

The issue has these sections:

| Section | Meaning | Action |
|---|---|---|
| **Pending Approval** | Update found, PR not yet created | Tick the box to get a PR |
| **Open** | PR exists | Review and merge it (see Step 7) |
| **Detected dependencies** | Everything Renovate parsed, per file | Check all 14 charts and the Gateway API entry are listed |
| **Errors / Warnings** | Lookup failures | Expected on the first run (see below) |

**Expected on the first run:**

- **`healthchecks` offers a major bump (v4) plus an odd digest update.** Its chart comes from
  `https://k8s-at-home.com/charts/`, which was archived in 2022. The index still resolves, so
  Renovate doesn't fail the lookup, but nothing new will ever be published there. Treat the v4 offer
  with suspicion, and move the chart to a maintained source.
- **`external-secrets` image `v0.10.0` under chart `0.20.3`.** The values file pins
  `external-secrets/external-secrets` `tag: "v0.10.0"` in two places. This overrides the chart's
  own default, so the controller may be running a version ten minor releases behind the chart.
  **Renovate does not detect these pins.** `helmcharts/external-secrets/values.yaml` isn't in its
  list of detected package files, so the dashboard stays silent about them. The fix is to delete
  the `tag:` overrides so the image follows the chart. Before doing that, check what is actually
  running:

  ```bash
  export KUBECONFIG=~/.kube/talos-hub.yaml
  kubectl get pods -n external-secrets -o jsonpath='{range .items[*]}{.spec.containers[*].image}{"\n"}{end}'
  ```

If a chart is **missing** from "Detected dependencies", its `Chart.yaml` didn't parse. Run
`helm dependency list helmcharts/<chart>` to see why.

## 6. Handle a Gateway API PR

Renovate updates the version string in all four places, but the CRDs themselves live in the
vendored manifest. Merging the PR as-is would bump `appVersion` and deploy the **old** CRDs.
Before merging, re-vendor the manifest on the PR branch:

```bash
gh pr checkout <pr-number>
V=$(sed -n 's/^appVersion: "\(.*\)"/\1/p' helmcharts/gateway-api-crds/Chart.yaml)
curl -fsSL "https://github.com/kubernetes-sigs/gateway-api/releases/download/${V}/experimental-install.yaml" \
  -o helmcharts/gateway-api-crds/templates/experimental-install.yaml
grep -c "bundle-version: ${V}" helmcharts/gateway-api-crds/templates/experimental-install.yaml   # > 0
git commit -am "chore(gateway-api-crds): vendor ${V} experimental-install.yaml"
git push
```

Also update the version mentioned in `helmcharts/gateway-api-crds/README.md`. It must stay the
**experimental** channel. The standard channel drops `TCPRoute`, which `cloudnative-pg` and
`victoria-metrics` depend on.

## 7. Review and merge update PRs

For every Renovate PR:

1. **Read the upstream release notes** that Renovate links in the PR body. For a **major** bump,
   also read the chart's upgrade or migration notes.
2. **Diff the render** to see exactly what will change on the cluster:

   ```bash
   gh pr checkout <pr-number>
   CHART=helmcharts/<chart>
   render() {
     local overlay=()
     [ -f "$CHART/values/hub.yaml" ] && overlay=(-f "$CHART/values/hub.yaml")
     helm dependency build "$CHART" >/dev/null && helm template x "$CHART" -f "$CHART/values.yaml" "${overlay[@]}"
   }
   render > /tmp/new.yaml
   git checkout main && render > /tmp/old.yaml && git checkout -
   diff /tmp/old.yaml /tmp/new.yaml
   ```

   Not every chart has a `values/hub.yaml` overlay. `render` adds it only when it exists.

   `harbor` renders differently every time (generated secrets and CA), so render `main` twice
   first to learn the noise. See CLAUDE.md → *Three charts are non-deterministic*.
3. **Check for renamed or removed values keys.** If upstream renamed a key this repo sets, the
   override is silently ignored. Compare the chart's new `values.yaml` against our values file.
4. **For `argocd` only:** bump the wrapper's own `version` and `appVersion` in
   `helmcharts/argocd/Chart.yaml` on the PR branch, as the PR body notes.
5. **Merge, then watch the sync:**

   ```bash
   export KUBECONFIG=~/.kube/talos-hub.yaml
   kubectl get applications -n argocd | grep <chart>
   kubectl get externalsecret -A | grep -v SecretSynced
   ```

   Wait for the Application to reach `Synced` / `Healthy`. Then check that no ExternalSecret has
   gone unhealthy, because a chart upgrade that changes a secret name or key fails quietly.

**Upgrade order.** Work through the dashboard from lowest to highest blast radius:

| Order | Charts | Why |
|---|---|---|
| 1 | `n8n`, `airflow`, `argo-events`, `argo-workflows`, `external-dns`, `cloudflared` | Workloads; failures stay contained |
| 2 | `cert-manager`, `external-secrets` | Cluster-wide, but upgrades are routine |
| 3 | `argocd`, `cilium`, `longhorn`, `harbor`, `cluster-api`, `gateway-api-crds` | Core infrastructure. One at a time, never on a Friday |

A `cilium` or `longhorn` failure takes down networking or storage for **every** workload. Argo CD
itself may be among them, which leaves you without the tool you'd use to roll back. For these, have
the previous version ready to revert (`git revert <merge-sha> && git push`), and read the upstream
upgrade guide before merging.

## 8. Relax the gate (optional, after a few weeks)

Once the dashboard is clean and a few PRs have gone through without problems, let low-risk patch
and minor updates open PRs on their own. Add this to `packageRules`:

```json
{
  "matchFileNames": [
    "helmcharts/n8n/**",
    "helmcharts/airflow/**",
    "helmcharts/argo-events/**",
    "helmcharts/argo-workflows/**",
    "helmcharts/external-dns/**",
    "helmcharts/cloudflared/**"
  ],
  "matchUpdateTypes": ["minor", "patch"],
  "dependencyDashboardApproval": false
}
```

Keep majors and the tier-3 charts behind the dashboard. **Do not enable `automerge`.** An
automerged PR is an unreviewed deploy to hub.

---

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| No Dependency Dashboard issue after install | The app isn't scoped to the repo, or `renovate.json` is invalid. Check the run log on developer.mend.io |
| "Action Required: Fix Renovate Configuration" issue | Config error. Rerun Step 2 and fix it |
| A chart's PR doesn't touch `Chart.lock` | `helm dependency update` failed in Renovate's sandbox (usually an unreachable repo). See the PR's artifact warning |
| Gateway API entry missing from the dashboard | A `matchStrings` regex no longer matches after a file was reformatted. Check that the four lines listed in [What Renovate tracks here](#what-renovate-tracks-here) still look the same |
| Same update keeps reappearing after merge | The wrapper `Chart.yaml` was bumped but `Chart.lock` wasn't committed |

---
name: release
description: >
  OLM release cycle for kubeheal-operator — version bump, bundle regeneration,
  catalog update, image publishing, and git tagging. Covers everything from
  editing VERSION in the Makefile through the CI release job completing on Quay.
metadata:
  triggers:
    - cutting a new operator version
    - after syncing the Helm chart from openshift-aiops-platform upstream
  version_as_of: "0.1.10"
  companion_skill: runbook-update
---

# Release Skill — kubeheal-operator

## Quick Diagnostics

Run these before doing anything else. If any check fails, **stop and reconcile**
— the instructions below may be stale.

```bash
# 1. VERSION in Makefile must match the last tag
grep '^VERSION ?=' Makefile
# Expected: VERSION ?= <current-released-version>  (Makefile:6)

# 2. CSV version must match Makefile VERSION
grep 'version:' bundle/manifests/kubeheal-operator.clusterserviceversion.yaml | grep -v '^\s*//'
# Expected: version: <same>  (CSV:532)

# 3. CSV containerImage must carry the same tag
grep 'containerImage:' bundle/manifests/kubeheal-operator.clusterserviceversion.yaml
# Expected: quay.io/takinosh/kubeheal-operator:v<same>  (CSV:104)

# 4. config/manager/kustomization.yaml image tag must match
grep 'newTag' config/manager/kustomization.yaml
# Expected: newTag: v<same>  (config/manager/kustomization.yaml:8)

# 5. Helm chart lint must pass (the local test gate)
make test
# Expected: "All tests passed."  (Makefile:test)

# 6. Confirm working tree is clean before starting
git status --short
# Expected: empty output
```

If `make test` fails, fix the chart before proceeding.
If version fields disagree across files, a prior release was left half-finished —
reset to the last clean tag and start over.

---

## The Release Task

### Context

Every operator version requires:
- A VERSION bump in `Makefile:6`
- OLM bundle regeneration (`bundle/manifests/`, `bundle/metadata/`)
- A manually updated `catalog/catalog.yaml` (see [Known Drift](#known-drift))
- A git tag `v<VERSION>` that triggers the CI release job
- A subsequent run of the companion `runbook-update` skill

**Prerequisites stated in repo:**
- `helm` v3.16+ (`CONTRIBUTING.md:28`)
- `operator-sdk` v1.42+ (`CONTRIBUTING.md:28`, `Makefile:51`)
- `podman` or `docker` (`Makefile:54`, `CONTRIBUTING.md:28`)
- Write access to `quay.io/takinosh` repository (secrets `QUAY_USERNAME` / `QUAY_PASSWORD` in GitHub; `ci.yml:release`)
- `kustomize` (auto-downloaded to `bin/` by `make kustomize`; `Makefile:kustomize`)
- `opm` v1.55.0 (auto-downloaded to `bin/` by `make opm`; `Makefile:opm`)

### Steps

#### Step 1 — Decide the new version

> **APPROVAL STOP**: confirm the new version string with the maintainer before
> editing any file. No semver policy is documented in this repo (INFERRED — see below).

Determine `NEW_VERSION` (e.g., `0.1.11`).

#### Step 2 — Bump VERSION in Makefile

Edit `Makefile:6`:
```
VERSION ?= <NEW_VERSION>
```

The following derived values update automatically at build time (no manual edits):
- `IMG` → `quay.io/takinosh/kubeheal-operator:v<NEW_VERSION>` (`Makefile:57`)
- `BUNDLE_IMG` → `quay.io/takinosh/kubeheal-operator-bundle:v<NEW_VERSION>` (`Makefile:36`)
- `CATALOG_IMG` → `quay.io/takinosh/kubeheal-operator-catalog:v<NEW_VERSION>` (`Makefile:223`)

#### Step 3 — Regenerate the OLM bundle

```bash
make bundle
```

This command (`Makefile:bundle`, lines 188–194) does three things in sequence:
1. `operator-sdk generate kustomize manifests` — refreshes ClusterServiceVersion skeleton
2. `cd config/manager && kustomize edit set image controller=$(IMG)` — writes `v<NEW_VERSION>` into `config/manager/kustomization.yaml:8`
3. `kustomize build config/manifests | operator-sdk generate bundle` — regenerates everything under `bundle/`
4. `operator-sdk bundle validate ./bundle` — validates the output

After running, verify these files changed and contain the new version:
```bash
grep 'version:' bundle/manifests/kubeheal-operator.clusterserviceversion.yaml
grep 'containerImage:' bundle/manifests/kubeheal-operator.clusterserviceversion.yaml
grep 'newTag' config/manager/kustomization.yaml
```

**Do not blindly accept the regenerated bundle.** Diff the output against the
prior version and confirm:
- Only version strings and expected content changed
- No sensitive values (credentials, cluster URLs) crept into the manifests
- `operator-sdk bundle validate ./bundle` exits 0

#### Step 4 — Update catalog/catalog.yaml

> **APPROVAL STOP**: this step modifies a cluster-serving artifact. Confirm
> before proceeding.

`catalog/catalog.yaml` is the file-based OLM catalog served by `catalog.Dockerfile:3`
(`COPY catalog /configs`). No Makefile target updates it automatically (see
[Known Drift](#known-drift)).

Add a new bundle entry for `v<NEW_VERSION>` to `catalog/catalog.yaml`, following
the existing schema (`schema: olm.bundle`, `schema: olm.channel`). The upgrade
graph (`replaces:` field) is **not documented** in the repo — confirm with the
maintainer whether the new version should replace the previous one.

After editing, validate:
```bash
bin/opm validate catalog/
# If bin/opm is not present: make opm first
```

#### Step 5 — Run local gates

```bash
make test
```
Expected: `All tests passed.` (`Makefile:test`)

This is the only gate that can run locally without cluster access.

#### Step 6 — Commit

```bash
git add Makefile bundle/ catalog/ config/manager/kustomization.yaml
git status
```

Review `git status` output carefully. Stage only the files listed above.
Do not stage `bin/` (auto-downloaded tools) or any secret file.

```bash
git commit -m "release: v<NEW_VERSION> - <one-line summary of changes>"
```

Commit message format follows Conventional Commits (`CONTRIBUTING.md:54`).

#### Step 7 — Tag and push

> **APPROVAL STOP**: tagging triggers the CI release job, which pushes images
> to Quay. Confirm before running.

```bash
git tag v<NEW_VERSION>
git push origin main
git push origin v<NEW_VERSION>
```

The `release` CI job (`ci.yml:release`) fires on `refs/tags/v*` and:
1. Builds and pushes the operator image (`quay.io/takinosh/kubeheal-operator:v<N>` and `:latest`)
2. Regenerates the bundle and pushes the bundle image
3. Builds and pushes the catalog image via `opm index add --mode semver`

#### Step 8 — Verify CI

Watch `.github/workflows/ci.yml` `release` job on GitHub Actions. All four jobs
(`lint` → `build` + `bundle-validate` → `release`) must succeed.

After the release job completes, verify the catalog image is reachable:
```bash
podman pull quay.io/takinosh/kubeheal-operator-catalog:v<NEW_VERSION>
```

#### Step 9 — Update runbooks

Run the companion `runbook-update` skill to update version strings in
`docs/runbooks/install-operator.md` and `docs/runbooks/full-platform-deployment.md`.

---

## E2E Validation (Optional, Requires Cluster)

The script at `.claude/skills/scripts/rosa-e2e-test.sh` (symlink →
`scripts/rosa-e2e-test.sh`) validates the OLM bundle install on a live cluster.
Run it after pushing images but before closing the release:

```bash
.claude/skills/scripts/rosa-e2e-test.sh \
  --bundle-image quay.io/takinosh/kubeheal-operator-bundle:v<NEW_VERSION>
```

Prerequisites stated in `scripts/rosa-e2e-test.sh:106-131`: `oc` CLI, `operator-sdk`
CLI, cluster-admin access, OLM available on the target cluster.

> **This script creates and deletes real cluster resources.** Run it only
> against a non-production cluster, and review its `--tier` and `--skip-cleanup`
> flags before invoking.

---

## Common Failure Modes

**1. `make bundle` fails with "operator-sdk: command not found"**
- Symptom: `Makefile:189` invokes `$(OPERATOR_SDK)` but the binary is absent.
- Cause: `operator-sdk` was not downloaded. Run `make operator-sdk` first
  (`Makefile:operator-sdk`).
- Note: `ci.yml:bundle-validate` downloads `operator-sdk_linux_amd64` inline;
  local invocation relies on the auto-download target.

**2. Bundle validate fails with "invalid RBAC API group"**
- Symptom: `operator-sdk bundle validate` reports an RBAC group mismatch.
- Cause: This occurred at v0.1.10 — the CSV ClusterRole listed `kubeheal.io`
  instead of `mlops.mlops.dev` for `NotebookValidationJob` resources
  (`docs/runbooks/install-operator.md:788-793`).
- Response: Inspect the generated ClusterRole in `bundle/manifests/` and correct
  the API group before committing.

**3. `catalog/catalog.yaml` out of date after release**
- Symptom: Old catalog image (from `catalog.Dockerfile`) serves stale channel
  data; `make catalog-build` builds a new image but `catalog/catalog.yaml`
  still references the old version.
- Cause: `make catalog-build` uses `opm index add` to create the catalog image
  directly (`Makefile:235`) and does NOT update `catalog/catalog.yaml`. See
  [Known Drift](#known-drift).
- Response: Manually update `catalog/catalog.yaml` with the new bundle entry and
  run `bin/opm validate catalog/`.

**4. E2E script uses stale default bundle image**
- Symptom: `rosa-e2e-test.sh` runs against `v0.1.0` even after a new release.
- Cause: `scripts/rosa-e2e-test.sh:21` defaults to
  `quay.io/takinosh/kubeheal-operator-bundle:v0.1.0` (stale). See
  [Known Drift](#known-drift).
- Response: Always pass `--bundle-image quay.io/takinosh/kubeheal-operator-bundle:v<NEW_VERSION>`.

**5. CI `release` job fails at Quay login**
- Symptom: `docker login` step in `ci.yml:release` fails.
- Cause: `secrets.QUAY_USERNAME` or `secrets.QUAY_PASSWORD` missing or expired
  in the GitHub repository settings.
- Response: Rotate credentials in GitHub → Settings → Secrets.

**6. `config/manager/kustomization.yaml` not updated after `make bundle`**
- Symptom: `newTag` still shows the old version after regeneration.
- Cause: `make bundle` runs `kustomize edit set image controller=$(IMG)`
  (`Makefile:190`), but `kustomize` binary may not be in `bin/` and global
  `kustomize` is a different version.
- Response: Run `make kustomize` before `make bundle` to ensure the correct
  binary is in `bin/`.

---

## Known Drift

| Item | Stale Value | Authoritative Source |
|---|---|---|
| `scripts/rosa-e2e-test.sh:21` default `BUNDLE_IMG` | `v0.1.0` | `Makefile:6` (`VERSION ?= 0.1.10`) — always pass `--bundle-image` explicitly |
| `catalog/catalog.yaml` | Reflects versions up to whatever was last manually edited | `Makefile:bundle` output — no Makefile target updates this file; see Step 4 |
| `ci.yml:bundle-validate` downloads `operator-sdk_linux_amd64` only | Hardcoded to `v1.42.3` | `Makefile:51` (`OPERATOR_SDK_VERSION ?= v1.42.3`) — these are consistent today; must be kept in sync manually |
| `docs/runbooks/` version strings | `v0.1.10` hardcoded in ~15 command blocks | `Makefile:6` — the companion `runbook-update` skill handles these |

---

## Version & Dependency Sync

The following surfaces must all carry the same `v<VERSION>` after a release.
When one changes, all must change together:

| Surface | File | Field | Current Value |
|---|---|---|---|
| Operator version | `Makefile:6` | `VERSION ?=` | `0.1.10` |
| Operator image tag | `config/manager/kustomization.yaml:8` | `newTag:` | `v0.1.10` |
| CSV version | `bundle/manifests/kubeheal-operator.clusterserviceversion.yaml:532` | `version:` | `0.1.10` |
| CSV containerImage | `bundle/manifests/kubeheal-operator.clusterserviceversion.yaml:104` | `containerImage:` | `quay.io/takinosh/kubeheal-operator:v0.1.10` |
| Bundle channel | `bundle/metadata/annotations.yaml:7` | channel | `alpha` |

Additional dependency pins (tool versions — not tied to operator version):

| Tool | Makefile Pin | CI Pin |
|---|---|---|
| `operator-sdk` | `Makefile:51` → `v1.42.3` | `ci.yml:bundle-validate` → `v1.42.3` (consistent) |
| `kustomize` | `Makefile:kustomize` → `v5.6.0` | not pinned in CI |
| `helm-operator` | `Makefile:helm-operator` → `v1.42.3` | not used in CI |
| `opm` | `Makefile:opm` → `v1.55.0` | not pinned in CI |

Helm chart versions are independent of the operator version:
- `helm-charts/self-healing-platform/Chart.yaml:5` — `version: 1.0.0`
- `helm-charts/self-healing-platform/Chart.yaml:6` — `appVersion: "1.0.0"`

These are synced from the upstream `openshift-aiops-platform` repo (see
[Known Drift](#known-drift) and the chart-sync procedure, which is undocumented).

---

## Validation Criteria

After completing all steps, all of these must pass:

| Gate | Command | Reproduced Locally? |
|---|---|---|
| Helm lint | `make test` | Yes |
| Bundle validate | `make bundle` (runs validate inline) | Yes, if `operator-sdk` present |
| CI lint job | GitHub Actions `lint` job | No — requires push |
| CI build job | GitHub Actions `build` job | No — requires push |
| CI bundle-validate job | GitHub Actions `bundle-validate` job | No — requires push |
| CI release job | GitHub Actions `release` job | No — requires `v*` tag and Quay secrets |
| OLM E2E | `.claude/skills/scripts/rosa-e2e-test.sh --bundle-image …` | No — requires live OpenShift cluster with OLM |

The CI release job is the definitive gate. Local `make test` is the only gate
that can be confirmed without cluster or registry access.

---

## Related Skills

- **`runbook-update`** (companion, same repo): update version strings in
  `docs/runbooks/` after a release. Run immediately after Step 7.
- Helm chart sync from upstream is out of scope for this skill; no documented
  procedure exists in this repo — see [Known Drift](#known-drift).

---

## Write-Back Rule

When this skill's instructions diverge from what the repo actually requires —
a changed Makefile target, a new field that must be updated, a retired step, a
new failure mode observed in a release — update this file and add a note marking
the change for maintainer review. Do not silently work around stale instructions.
Specifically flag: any change to the `VERSION` pin surfaces table, any new CI job
added to `ci.yml`, and any change to `catalog/catalog.yaml` update procedure.

---

## INFERRED (Not Documented in This Repo)

The following statements are inferred from tooling conventions or general OLM
practice, not from any file in this repo:

- **Semver policy**: no semver bump rules (patch/minor/major) are stated.
  `CONTRIBUTING.md` lists Conventional Commits types (`feat`, `fix`, etc.) but
  does not map them to version increments.
- **catalog/catalog.yaml update mechanism**: the repo contains this file and
  `catalog.Dockerfile` COPYs it, but no Makefile target regenerates it.
  `make catalog-build` builds the catalog *image* via `opm index add` without
  touching `catalog/catalog.yaml`. The update procedure (e.g., `opm render` or
  manual edit) is not documented.
- **upgrade graph**: the CSV has no `replaces:` field (`bundle/manifests/`).
  Whether new versions should set `replaces:` for OLM upgrade continuity is not
  stated in the repo.
- **chart sync cadence**: one commit (`5ec6045`: `chore: sync chart from
  openshift-aiops-platform@4808c303`) shows the pattern but no schedule,
  trigger, or procedure is documented.
- **release readiness criteria**: no documented definition of when a commit set
  qualifies for a release tag (e.g., "all issues in milestone closed",
  "E2E green").

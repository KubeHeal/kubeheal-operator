# AGENTS.md — kubeheal-operator

Orientation for agents working in this repository. Read this file first, then
the relevant skill before doing any work. Do not repeat what the skills say.

---

## What This Project Is

The KubeHeal Operator automates deployment and lifecycle management of the
KubeHeal AIOps Self-Healing Platform on OpenShift clusters. It wraps the
platform Helm chart (`helm-charts/self-healing-platform/`) into an
OLM-compatible operator, enabling installation from OperatorHub via a
`SelfHealingPlatform` custom resource (`config/crd/`). — `README.md:19`

The operator is **Helm-based** (not generated Go): the reconcile loop is
`helm-operator run` (`Makefile:run`). There is no application business logic
to compile; the primary artifacts are:

- OLM bundle manifests under `bundle/` and `catalog/`
- Helm chart templates under `helm-charts/self-healing-platform/templates/`
- Kustomize layers under `config/`
- Container images pushed to `quay.io/takinosh/` (operator, bundle, catalog)

The chart is periodically synced from the external
`openshift-aiops-platform` repo (see Known Drift below). — commit `5ec6045`

---

## Where to Start

### Local Gates (no cluster required)

```bash
# Lint the Helm chart and dry-render it — the only local test gate
make test
# Expected: "All tests passed."  (Makefile:test)
```

```bash
# Regenerate and validate the OLM bundle
make bundle
# Requires: operator-sdk v1.42+ (auto-downloaded by make operator-sdk)
# Expected: operator-sdk bundle validate ./bundle exits 0  (Makefile:bundle)
```

### Version Source of Truth

```bash
grep '^VERSION ?=' Makefile
# Makefile:6 — single source of truth for all image tags and CSV version
```

### Entry Points by Task

| Task | First command | Skill |
|---|---|---|
| Cut a new operator release | Read `.claude/skills/release.md` | `release` |
| Update runbook docs after release | Read `.claude/skills/runbook-update.md` | `runbook-update` |
| Run E2E against a live cluster | `.claude/skills/scripts/rosa-e2e-test.sh --bundle-image <img>` | `release` §E2E |
| Understand deployment procedure | `docs/runbooks/install-operator.md` | — |
| Understand full platform deploy | `docs/runbooks/full-platform-deployment.md` | — |

---

## Skill Index

Both skills live under `.claude/skills/`. Read the full skill before acting.

| Skill file | name | Description |
|---|---|---|
| `.claude/skills/release.md` | `release` | OLM release cycle for kubeheal-operator — version bump, bundle regeneration, catalog update, image publishing, and git tagging. Covers everything from editing VERSION in the Makefile through the CI release job completing on Quay. |
| `.claude/skills/runbook-update.md` | `runbook-update` | Update docs/runbooks/ after a kubeheal-operator release or operational change. Covers every hardcoded version string, the "last tested" metadata, and troubleshooting entries that reference specific operator versions. |

A symlink at `.claude/skills/scripts/rosa-e2e-test.sh` points to
`scripts/rosa-e2e-test.sh` — the tiered OLM E2E test script. The `release`
skill documents when and how to invoke it.

---

## Boundaries and Approval Stops

Every path below is **approval-gated**. No agent may auto-run these.

| Action | What it touches | Where the stop lives |
|---|---|---|
| `git tag v<N>` + `git push origin v<N>` | Triggers CI release job; pushes operator, bundle, and catalog images to `quay.io/takinosh/` | `.claude/skills/release.md` §Step 7 |
| `make bundle` output committed | Writes generated OLM manifests to `bundle/`; consumed by live cluster installs | `.claude/skills/release.md` §Step 3 (validate before committing) |
| Edit `catalog/catalog.yaml` | Modifies the file-based OLM catalog served by `catalog.Dockerfile` | `.claude/skills/release.md` §Step 4 |
| `make docker-push` / `make bundle-push` / `make catalog-push` | Pushes images to public registry | CI-only via `ci.yml:release`; never run locally without explicit approval |
| `make deploy` / `make install` | Applies CRDs and controller to the cluster in `~/.kube/config` | `Makefile:deploy`, `Makefile:install` — cluster-destructive; requires explicit approval |
| `make undeploy` / `make uninstall` | Removes controller and CRDs from the cluster | `Makefile:undeploy`, `Makefile:uninstall` — cluster-destructive; requires explicit approval |
| `scripts/rosa-e2e-test.sh` (via `.claude/skills/scripts/rosa-e2e-test.sh`) | Creates and deletes real cluster resources across three tiers | `.claude/skills/release.md` §E2E — non-production cluster only |

---

## Maintainer Rules

These rules are verified in the repository and apply to all contributions.

**Conventional Commits** (`CONTRIBUTING.md:54`):
```
<type>(<scope>): <description>
```
Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`.
Examples from git history: `docs(runbook): …`, `fix(bundle): …`, `feat(scripts): …`

**Pull Request requirements** (`.github/pull_request_template.md`):
- `make test` must pass (Helm lint + template render)
- Documentation updated if behaviour changes
- No secrets or credentials in the diff

**Issue reporting** (`.github/ISSUE_TEMPLATE/bug_report.md`):
Bugs must include operator version, OpenShift version, cluster topology
(HA/SNO/ROSA), and logs from `oc logs -n kubeheal-system`.

**Security vulnerabilities** (`SECURITY.md`):
Report privately via GitHub Security Advisories only — never as a public issue.

**License** (`LICENSE`): Apache 2.0. All contributions licensed under the same.
(`CONTRIBUTING.md:96`)

---

## Known Drift

Treat these as cautions. The authoritative source for each is named.

| Item | Caution | Authoritative source |
|---|---|---|
| `scripts/rosa-e2e-test.sh:21` | Default `BUNDLE_IMG` is `v0.1.0` — stale. Always pass `--bundle-image` explicitly. | `Makefile:6` (`VERSION ?= 0.1.10`) |
| `catalog/catalog.yaml` | No Makefile target regenerates this file. `make catalog-build` builds the catalog *image* via `opm index add` without updating `catalog/catalog.yaml`. Manual update required on each release. | `Makefile:catalog-build`; `catalog.Dockerfile:3` |
| `docs/runbooks/install-operator.md` lines 716, 754, 793 | Reference `Operator v0.1.11+` as a future fix. These become stale when v0.1.11 ships. | Makefile VERSION and the release notes for v0.1.11 |
| `docs/runbooks/install-operator.md:949` | References `ADR-065` in the external `openshift-aiops-platform` repo — not inspected; content unverified. | External repo |
| `docs/runbooks/full-platform-deployment.md` Appendix | References `create-rosa-cluster.sh` in the external `openshift-aiops-platform` repo — not inspected. | External repo |
| Helm chart sync | No documented sync procedure. One commit (`5ec6045`) shows the pattern. No Makefile target, no cadence, no verification steps are defined. | Undocumented — flag before syncing |

---

## Nested Files

No nested `AGENTS.md` files exist in this repo. If subdirectory skills are
added later, name them here with their scope.

# Agent Harness Quickstart — kubeheal-operator

This file is orientation only. Read in this order:

1. **This file** — where things are and what order to read them
2. **`AGENTS.md`** (repo root) — project identity, skill index, approval stops, maintainer rules, known drift
3. **The relevant skill** under `.claude/skills/` — procedure, commands, failure modes

---

## What This Repo Is

A Helm-based OLM operator for the KubeHeal AIOps Self-Healing Platform on
OpenShift. The operator wraps a Helm chart (`helm-charts/self-healing-platform/`)
into a `SelfHealingPlatform` CRD deployable from OperatorHub. — `README.md:19`

There is no compiled Go in the main reconcile loop. The primary recurring
work is releasing new operator versions and keeping runbook documentation
in sync with each release.

---

## Skills and What They Cover

Skills live at `.claude/skills/`. Each skill teaches one recurring task
with cited commands, failure modes, and approval stops.

| Path | Covers |
|---|---|
| `.claude/skills/release.md` | OLM release cycle: VERSION bump, `make bundle`, catalog update, git tag, CI release job (`ci.yml:release`), and E2E validation via `scripts/rosa-e2e-test.sh` |
| `.claude/skills/runbook-update.md` | Post-release update of `docs/runbooks/install-operator.md` and `docs/runbooks/full-platform-deployment.md` — every hardcoded version string, metadata dates, and troubleshooting entries |

The companion script `.claude/skills/scripts/rosa-e2e-test.sh` is a symlink
to `scripts/rosa-e2e-test.sh`. The `release` skill documents when to invoke it.

---

## Evidenced Entry Points

These are the commands cited in the Stage 1 inventory and reflected in `AGENTS.md`:

| Purpose | Command | Source |
|---|---|---|
| Local test gate (Helm lint + dry render) | `make test` | `Makefile:test` |
| OLM bundle regeneration and validate | `make bundle` | `Makefile:bundle` |
| Check current operator version | `grep '^VERSION ?=' Makefile` | `Makefile:6` |
| Run tiered OLM E2E (needs live cluster) | `./scripts/rosa-e2e-test.sh --bundle-image <img>` | `scripts/rosa-e2e-test.sh:14-16` |

For deployment, installation, and cluster operations — refer to the runbooks
in `docs/runbooks/`, not to this file.

---

## Approval-Gated Paths

Several paths in this repo affect live infrastructure or public registries.
They are listed in `AGENTS.md` §Boundaries and Approval Stops. No agent should
auto-run them. The `release` skill carries the explicit approval stops at each
relevant step.

---

## Where to Go Next

- Cutting a release → `.claude/skills/release.md`
- Updating docs after a release → `.claude/skills/runbook-update.md`
- Deploying or troubleshooting the platform → `docs/runbooks/install-operator.md`
  or `docs/runbooks/full-platform-deployment.md`
- Contribution rules, commit conventions, PR checklist → `CONTRIBUTING.md`
- Known drift and cautions → `AGENTS.md` §Known Drift

---
name: runbook-update
description: >
  Update docs/runbooks/ after a kubeheal-operator release or operational change.
  Covers every hardcoded version string, the "last tested" metadata, and
  troubleshooting entries that reference specific operator versions.
metadata:
  triggers:
    - immediately after a release (companion to the release skill)
    - when a cluster prerequisite procedure changes (auth flow, IAM policy, OCP version)
    - when a new known issue or troubleshooting entry is confirmed in the field
  companion_skill: release
---

# Runbook Update Skill — kubeheal-operator

## Quick Diagnostics

Run these before editing. If the version in the Makefile does not match what
the runbooks contain, a previous update was likely left unfinished.

```bash
# 1. What is the current operator version?
grep '^VERSION ?=' Makefile
# Source of truth: Makefile:6

# 2. What version do the runbooks currently document?
grep -n 'v0\.' docs/runbooks/install-operator.md | head -20
grep -n 'v0\.' docs/runbooks/full-platform-deployment.md | head -20

# 3. Are the runbooks already up to date?
# If every hit already shows the new version, nothing to do.

# 4. Working tree must be clean (or at least: no staged runbook changes)
git status --short
```

If Makefile VERSION and runbook versions agree, stop — there is nothing to update.

---

## The Runbook Update Task

### Scope

Two files require version-string updates after every release:

| File | Location |
|---|---|
| Operator install runbook | `docs/runbooks/install-operator.md` |
| Full platform deployment runbook | `docs/runbooks/full-platform-deployment.md` |

A third file, `docs/runbooks/README.md`, contains no version strings and
does not need updating.

### Versioned Fields — install-operator.md

Every field below must be updated to `v<NEW_VERSION>` after a release:

| Line (at v0.1.10) | Content | What to update |
|---|---|---|
| `142` | `oc run test-pull --image=quay.io/takinosh/kubeheal-operator:v0.1.10` | operator image tag |
| `184` | `image: quay.io/takinosh/kubeheal-operator-catalog:v0.1.10` | catalog image tag |
| `259` | `kubeheal-operator.v0.1.10` shows `Succeeded` | CSV name |
| `660` | `Verify you are running v0.1.10 or later.` | minimum version reference |
| `677` | `Version v0.1.10 sets memory limits to 512Mi.` | version-specific fix note |
| `988` | Version History table row | add new row; do not remove existing rows |

Additionally update the metadata header:
- `Last Updated:` date
- `Last Tested:` date and OCP version (e.g., `ROSA OCP 4.22.15`)

Lines 716–808 contain troubleshooting entries that reference `v0.1.11+` as the
fix version. When releasing v0.1.11, convert those "future fix" references to
plain-past statements and remove the workaround blocks if the workaround no
longer applies.

### Versioned Fields — full-platform-deployment.md

| Line (at v0.1.10) | Content | What to update |
|---|---|---|
| `40` | `KubeHeal operator v0.1.10 running` | operator version in "Expected Outcome" |
| `659` | `image: quay.io/takinosh/kubeheal-operator-catalog:v0.1.10` | catalog image tag |
| `1361` | Version History table row | add new row; do not remove existing rows |

Additionally update the metadata header:
- `Last Updated:` date
- `Last Tested:` date and OCP version
- `Next Review:` date (conventionally 3 months ahead per existing pattern)

### Operational-Change Updates (non-release)

When a cluster procedure changes — auth flow, IAM policy, OCP version
requirement, prerequisite operator channel — update only the affected section.
The `docs(runbook):` commit prefix is established convention (`CONTRIBUTING.md:54`,
and confirmed by commits `dedd3c7`, `c5b1645`, `b264151`).

Checklist for operational updates:
- [ ] Identify the section heading in the affected runbook
- [ ] Update the procedure text and any command blocks
- [ ] Update `Last Updated:` metadata in the header
- [ ] Do NOT touch version strings unless the operational change is tied to a
  specific operator version

### New Troubleshooting Entries

When a new failure mode is confirmed in the field, add it as a new numbered
"Issue N" section following the existing format in
`docs/runbooks/install-operator.md` (lines 630–838 show the pattern):

```markdown
### Issue N: <Short Title>

**Symptoms**: ...

**Diagnosis**:
\```bash
<diagnostic commands>
\```

**Root Cause**: ...

**Solution**: ...
```

---

## Steps

#### Step 1 — Identify all version strings to update

```bash
NEW_VERSION="<new version, e.g. 0.1.11>"
grep -n "v0\." docs/runbooks/install-operator.md
grep -n "v0\." docs/runbooks/full-platform-deployment.md
```

Review every match and decide: replace with `v${NEW_VERSION}`, leave as a
historical reference (version history rows, "before vX.Y" troubleshooting text),
or drop if the workaround is now obsolete.

**Do not blindly replace all occurrences.** Troubleshooting entries that say
"this happened in v0.1.10" remain accurate historical context — they should not
be rewritten to say "this happened in v0.1.11".

#### Step 2 — Update install-operator.md

Edit `docs/runbooks/install-operator.md`. For each field in the
[Versioned Fields](#versioned-fields----install-operatormd) table:

- Replace the old catalog image tag with the new one
- Replace the old operator image tag
- Replace the old CSV name `kubeheal-operator.v<OLD>` with `kubeheal-operator.v<NEW>`
- Update metadata header dates
- Append a new Version History row (do not modify existing rows)

#### Step 3 — Update full-platform-deployment.md

Edit `docs/runbooks/full-platform-deployment.md`. Same pattern as Step 2 for the
fields in the [Versioned Fields](#versioned-fields----full-platform-deploymentmd)
table.

#### Step 4 — Validate

```bash
# Confirm no old version strings remain (substituting OLD_VERSION)
grep "v<OLD_VERSION>" docs/runbooks/install-operator.md
grep "v<OLD_VERSION>" docs/runbooks/full-platform-deployment.md
# Expected: zero output for each (or only inside historical notes where intended)

# Confirm new version is present
grep "v<NEW_VERSION>" docs/runbooks/install-operator.md
grep "v<NEW_VERSION>" docs/runbooks/full-platform-deployment.md
# Expected: at minimum the catalog image, operator image, and CSV name lines
```

#### Step 5 — Commit

```bash
git add docs/runbooks/install-operator.md docs/runbooks/full-platform-deployment.md
git status
# Review: only the two runbook files should be staged
git commit -m "docs(runbook): update for v<NEW_VERSION>"
```

Conventional Commits prefix `docs(runbook):` is established by existing commits
(`CONTRIBUTING.md:54`; commits `dedd3c7`, `c5b1645`, `b264151`).

---

## Common Failure Modes

**1. Old version string left in a command block**
- Symptom: A user follows the runbook, the command references a stale image tag,
  the pull fails or installs the wrong version.
- Cause: Grep did not cover all occurrences, or a code block was not in the
  initial grep result (e.g., inside a `<details>` block).
- Response: Run `grep -n "v<OLD>" docs/runbooks/*.md` after editing and inspect
  every remaining hit.

**2. Version History rows overwritten**
- Symptom: The runbook's Version History table loses the record of prior releases.
- Cause: A replace-all operation replaced historical version references.
- Response: Check `git diff docs/runbooks/` before committing. Version History
  rows must grow, not shrink.

**3. Troubleshooting "v0.1.11+" notes become stale**
- Symptom: `install-operator.md` says "Operator v0.1.11+ fixes X" but v0.1.11
  has shipped and the note was never updated.
- Cause: These notes reference a future version (`docs/runbooks/install-operator.md:716`,
  `:754`, `:793`) that was current-future at time of writing. When that version
  ships, the notes must be converted to past tense and the workaround blocks
  removed.
- Response: When releasing v0.1.11, search for `v0.1.11+` in both runbooks and
  convert each to a plain statement of the fix.

**4. "Last Tested" OCP version not updated**
- Symptom: Runbook header still says `ROSA OCP 4.22.15` after testing on a newer
  version.
- Cause: Oversight — the metadata header is easy to miss.
- Response: Both runbook headers carry `Last Tested:` lines. Update both.

---

## Known Drift

| Item | Current State | Authoritative Source |
|---|---|---|
| `docs/runbooks/install-operator.md` Appendix references `CLAUDE.md` in `openshift-aiops-platform` repo | External link; content not visible in this checkout | The external `CLAUDE.md` — treat as unverified. Do not copy its content into this repo's runbooks. |
| `install-operator.md` lines 716, 754, 793 reference `Operator v0.1.11+` as a future fix | These will become stale the moment v0.1.11 ships | The Makefile VERSION and release notes for v0.1.11 |
| `full-platform-deployment.md` ADR reference (`install-operator.md:949`) | `ADR-065` link points to `openshift-aiops-platform` repo; not inspected | External repo — unverified |

---

## Version & Dependency Sync

Runbook version strings are downstream of `Makefile:6` (`VERSION ?=`). The
chain is:

```
Makefile:6 (VERSION)
  → release skill (bumps version, regenerates bundle)
  → this skill (updates runbook strings)
```

Fields that must move together with every release:

| File | Fields |
|---|---|
| `docs/runbooks/install-operator.md` | catalog image tag, operator image tag, CSV name, `Last Updated`, `Last Tested`, Version History row |
| `docs/runbooks/full-platform-deployment.md` | operator version in Expected Outcome, catalog image tag, `Last Updated`, `Last Tested`, `Next Review`, Version History row |

Fields that move only when their underlying fact changes (not on every release):

| Field | Trigger |
|---|---|
| OCP version range (`4.20`, `4.21`, `4.22` in pre-flight checks) | New OCP version tested or dropped |
| Prerequisite operator channels (e.g., `stable-3.x` for RHOAI) | Upstream channel rename |
| Auth flow instructions (SSO vs token) | Red Hat auth policy change (last updated `dedd3c7`) |
| Cluster sizing table | Benchmark data changes |
| IAM policy JSON | AWS permission requirements change |

---

## Validation Criteria

There is no automated CI gate for runbook content. Validation is manual:

| Check | How |
|---|---|
| No old version strings remain (outside historical notes) | `grep -n "v<OLD>" docs/runbooks/*.md` → zero hits in command blocks |
| New version strings present | `grep -n "v<NEW>" docs/runbooks/*.md` → hits at expected lines |
| Version History rows appended, not replaced | `git diff docs/runbooks/` — table rows only grow |
| `make test` still passes (Helm chart unchanged) | `make test` → `All tests passed.` |
| PR checklist passes | `.github/pull_request_template.md` checklist items |

---

## Related Skills

- **`release`** (companion, same repo): the prerequisite — bump VERSION, regenerate
  bundle, build and push images. This skill runs immediately after.
- Cluster deployment, CR application, and E2E testing are out of scope for this
  skill; those are covered by `release` (Step 8, E2E section) and by the
  runbooks themselves.

---

## Write-Back Rule

When a runbook edit reveals that a command in this skill is wrong — a changed
line number, a new field that needs updating, a section renamed — update this
skill file and flag the change for maintainer review. Do not silently work around
stale line references. Specifically: if new command blocks appear in the runbooks
that contain hardcoded version strings, add them to the Versioned Fields table.

---

## INFERRED (Not Documented in This Repo)

The following statements are inferred from observation of the existing runbook
structure and commit history, not from any explicit policy file:

- **Review cadence**: both runbooks carry `Next Review:` dates set ~3 months ahead
  (`full-platform-deployment.md:1366`: `2027-01-02`, last updated `2026-10-02`).
  No review policy or owner assignment process is documented.
- **Who updates runbooks**: `CONTRIBUTING.md:76` says "Update documentation if
  behaviour changes" but names no owner. The git log shows all runbook commits
  from a single author.
- **Line numbers will drift**: the line references in this skill's Versioned Fields
  tables are accurate at commit `3e80c7f`. Every runbook edit shifts them. Use
  `grep -n` patterns, not line numbers, as the primary finding mechanism; treat
  line numbers as approximate guides only.

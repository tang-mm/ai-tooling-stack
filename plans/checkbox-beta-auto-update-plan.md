# Plan: automatic refresh of coverage guides on Checkbox beta releases

Status: draft for review. No code has been changed.
Date: 2026-12-02

This document records the findings from reviewing the project setup, the open
draft PR #129 and the current workflows, and the proposed design. It is a
local planning file and is not meant to be published on C3.

## 1. Background

The coverage guides are regenerated from Checkbox test plans. Two inputs
come from Checkbox beta, and they are sourced differently:

| Set | Checkbox source at generation time | Where it is set |
|---|---|---|
| Programme guides | Snaps `checkbox22` (`latest/beta`) and `checkbox` (`22.04/beta`) | `.github/workflows/make-docs.yml` (`snap install` steps) |
| Project guides | Git `beta` branch, cloned into `scripts/workspace/checkbox` and side-loaded | `scripts/load_checkbox_providers.sh` (`git clone -b beta`) |

Current versions at the time of review:

- Snap store, amd64: `checkbox22` `latest/beta` and `checkbox` `22.04/beta` are both `8.3.1-dev3`.
- Git `beta` branch HEAD: `6ff4b5ef8274c43fb1a1959bbdc22764e57dabbc`.
- Upstream tags: `v8.3.0` is the newest tag. Beta `-devN` versions have no git tag,
  so the branch SHA is the only reliable git reference for project guides.

Documentation set rules that the design must respect (from `ARCHITECTURE.md`,
`RELEASING.md`, `AGENTS.md`):

- Generated files are never edited by hand.
- Regeneration PRs are drafts. People review them. Nothing auto-merges.
- Only people create tags or releases.
- Partner, project and internal content must not reach a wider audience.

## 2. Findings

### 2.1 Existing automation on `main`

- `make-docs.yml` regenerates programme guides on push, PR and `workflow_call`,
  and opens a draft PR on `MAKE_DOC_BRANCH`. It is not triggered by Checkbox releases.
- `make-project-docs.yml` regenerates project guides and force-pushes
  `bot-update-project-coverage-guides`. Its PR step uses `gh pr create ... 2>/dev/null ||
  gh pr edit`, which hides errors.
- Neither job compares against the Checkbox version it last used, so nothing
  detects a new release.
- `make-project-docs.yml` builds each project through `build_cert_project_docs.sh`,
  which reads `project_id_list.txt`. The programme job runs `make html` only. Neither
  job checks the audience split (no partner or project content in public output).

### 2.2 PR #129 (`cdoc-287-auto-release-beta`, draft, last updated 2026-03-16)

Adds `monitor-checkbox-beta.yml`, `.github/release_versions.json` and
`workflow_call` inputs to both generation workflows. The branch is 6 commits behind
`main`, and `release_versions.json` still reads `v7.0.0-dev00`.

Problems found:

1. **Wrong channel.** It reads `checkbox latest/beta` through `snap info` text
   parsing, but `main` installs `checkbox --channel 22.04/beta` (see
   `make-docs.yml`, changed in #149).
2. **One signal, two inputs.** It watches only the programme snap version. Project
   guides come from the git `beta` branch, so the two can drift apart.
3. **Syntax error in the project PR step.** `COMMIT_SHA="` has no closing quote
   in `make-project-docs.yml`, so the step cannot run.
4. **Test-only step left in.** `Exit for testing` (`exit 0`) only ends its own step,
   so it has no effect and must be removed before merge.
5. **Missing permissions and secrets.** The monitor job sets no `permissions`.
   The project job's `LAUNCHPAD_GIT_SSH_KEY` is not passed when called through
   `workflow_call`, so the project run would fail.
6. **Repeated runs.** The version file is updated only when the bot PR merges. Until
   then, each scheduled run sees a "new" version and reruns both pipelines.
   There is no `concurrency` group, so runs can overlap.
7. **No checks on bot PRs.** PRs opened with `GITHUB_TOKEN` do not trigger
   `pull_request` workflows, so spelling and build checks never run on them.
8. **Stale metadata.** The version file records `v7.0.0-dev00`, which is out of date.

Its good ideas to keep: a committed version file, `workflow_call` inputs with a
`triggered_by` label, and the Checkbox version in the PR title and body.

### 2.3 Prerequisites that are not yet on `main`

- `fix-checkbox-mk-venv` (PR branch `fix-checkbox-mk-venv`). The current
  `load_checkbox_providers.sh` on `main` still calls `./mk-venv`, which was removed
  from Checkbox in canonical/checkbox#3071. Without the fix, project generation
  fails with `./mk-venv: No such file or directory`.
- **Inconsistency to resolve:** the PR description in the attachment says the fix
  keeps the old venv layout and that `just setup` was rejected because it creates a
  different environment. The branch head, `c15ea7a fix: set up Checkbox venv with
  just setup`, does the opposite. The description or the commit must be corrected
  before review.
- #153 (`fix: remove unavailable rst2html package`, open) and #152 (contributor
  guides, open). Both touch files this work depends on.

## 3. Proposed design

### 3.1 Detect a release

- Workflow: `monitor-checkbox-beta.yml`.
- Triggers: a weekday schedule and `workflow_dispatch` with `force` and `dry_run` inputs.
- Read versions as structured data:
  - snapd REST API, `GET /v2/find?name=<snap>` on the snapd socket
    (`/run/snapd.socket`, documented at
    <https://snapcraft.io/docs/reference/development/snapd-rest-api/>). The
    `channels` map gives `version` and `revision` per track and risk. It returns
    `checkbox22` `latest/beta` and `checkbox` `22.04/beta`, and no auth is needed.
    Parse it with `jq` instead of the text output of `snap info`.
    Do not use `select=refresh` together with `name`; snapd returns 400.
    Confirm in a dry run that the socket is available on the hosted runner image.
    The snapd REST API page does not describe store lookups in detail, so the
    response shape must be checked with a dry run before the workflow depends on it.
  - `git ls-remote` for the `beta` branch SHA.
- Readiness check: both snaps must report the same version, and that version must
  match `tools/release/get_version.py --dev-suffix --output-format tag` run at the
  `beta` SHA. If not, the snaps are still being built, so skip and wait for the next run.
- Release key: the snap version (for example `8.3.1-dev3`).

### 3.2 Decide whether to run

- Skip if the release key matches the version recorded on `main`, or the open bot PR.
- Record releases that produced no changes in an Actions cache entry keyed by version,
  so the same release is not regenerated every day.
- Use one `concurrency` group for all Checkbox refresh runs.

### 3.3 Regenerate, pinned to one release

- Move the generation steps into reusable workflows that take `checkbox_version` and
  `beta_sha` as inputs. The existing `make-docs.yml` and `make-project-docs.yml` keep
  their CI and release roles.
- Programme job: install the snaps, then fail if the installed version differs from
  the expected one.
- Project job: add an optional `CHECKBOX_REF` to `load_checkbox_providers.sh`
  so it checks out the exact `beta` SHA.
- Pass `LAUNCHPAD_GIT_SSH_KEY` explicitly, and only to the project job.
- Each job declares the minimum `permissions`.

### 3.4 Validate before opening a PR

- Fail on errors in the generator logs (`scripts/log-<plan>.log`).
- Every test plan must produce non-empty output.
- `make html-public`, `make html-partner` and `make html-projects TAG=all` must pass
  with warnings as errors, plus `make spelling` and `make woke`.
- Audience check: no project or partner content in public output.

### 3.5 Create or update the PR

- One stable branch per documentation set, rebuilt from `main` each run and
  force-pushed. A draft PR is created or updated and labelled `auto-beta-release`.
- Add a metadata file (for example `.github/checkbox-beta.json`, not
  `release_versions.json`) committed with the generated output. It records the
  version, snap revisions, `beta` SHA and date. After merge, it records what `main`
  documents.
- PR body: the Checkbox version, a compare link for the old and new SHA, a summary
  of tests added or removed and blocker changes (from `units-*.json`), and the
  validation results.
- If the org approves a GitHub App, use an App token so that normal PR checks run
  on the bot PR. Otherwise rely on the explicit checks in 3.4.

### 3.6 Report failures

- On failure, open or update one tracking issue labelled `checkbox-beta-refresh-failure`
  with the run link and version. Close it on the next success. This makes upstream
  breakage (for example the `mk-venv` removal) visible quickly.

### 3.7 Stays manual

- Merging, tagging (`v*`, `projects-v*`) and releases, as `RELEASING.md` requires.
- Secret rotation.

## 4. Delivery steps

Each step is a separate PR.

1. **Prerequisites.** Merge the `mk-venv` fix (after correcting its description) and
   #153 and #152.
2. **Reproducibility.** Add `CHECKBOX_REF` to `load_checkbox_providers.sh`. Add the
   metadata file and the validation gates.
3. **Split workflows.** Move generation into reusable workflows. Keep `make-docs.yml`
   and `make-project-docs.yml` for CI and tags.
4. **Monitor.** Add `monitor-checkbox-beta.yml`, the skip logic and the failure issue.
5. **Docs.** Update `ARCHITECTURE.md` (CI workflows table and automation access),
   `scripts/README.md` (automation branches and regeneration PRs), and the
   technical debt list (single force-pushed branch).

Test plan:

- Lint with `actionlint` and `zizmor` (see draft PR #132).
- Run `dry_run` on the fork `tang-mm/certification-docs` for each case:
  new version; same version; PR already open; release with no changes; snaps not yet
  built; forced failure, to check that the tracking issue opens and then closes.

## 5. Open decisions

1. No-change release: remember it silently in the cache (recommended), or open a PR
   that only updates the metadata file?
2. Token: GitHub App (needs org approval) or `GITHUB_TOKEN` with the explicit checks in 3.4?
3. Release key: snap version (recommended) or `beta` SHA? The SHA changes more often.
4. Schedule: how often should the monitor run?

## 6. Sources reviewed

- `ARCHITECTURE.md`, `RELEASING.md`, `AGENTS.md`, `CONTRIBUTING.md`, `scripts/README.md`
  (branch `docs-contributor-guides`, PR #152)
- `.github/workflows/make-docs.yml`, `.github/workflows/make-project-docs.yml` (`upstream/main`)
- `scripts/load_checkbox_providers.sh` (`upstream/main`)
- PR #129 branch `cdoc-287-auto-release-beta`: `monitor-checkbox-beta.yml`,
  `release_versions.json`, workflow diffs
- snapd REST API `GET /v2/find?name=` on the local snapd socket, and the Checkbox
  `beta` branch and tags (checked live on 2026-12-02). The `api.snapcraft.io` endpoint
  used in the first draft of this plan is not a documented public API and is removed.

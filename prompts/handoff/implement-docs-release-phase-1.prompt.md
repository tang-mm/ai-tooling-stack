ls
---
description: "Implement one pull request of phase 1 (HEXR docs published as GitHub releases instead of built in the image). Use when working on the docs-release phase 1 stack."
argument-hint: "Pull request to implement: 1, 2 or 3"
agent: "agent"
---

Implement pull request **${input:pr:1, 2 or 3}** of phase 1 of the documentation
decoupling in `canonical/hexr`. Implement only that pull request; stop at its
boundary.

## Read first

1. `AGENTS.md`, `.kb/agents.md`, `.kb/testing.md`, `.kb/pull-requests.md`,
   `.kb/hosted-documentation.md`, and `CONTRIBUTING.md` (commits, pull requests).
2. The plan: [docs-release-phase-1-plan.md](./docs-release-phase-1-plan.md).
   It is the source of truth for scope, bundle contract, flow, and verification.
3. `adr/0003-decouple-docs-delivery.md` for the wider design.
4. The current `Dockerfile`, `.dockerignore`, `Makefile`, `docs/Makefile`,
   `developer-docs/Makefile`, `pyproject.toml` (`docs` group),
   `.github/workflows/ci.yml`, `.github/workflows/cd.yml`,
   `scripts/fetch_certification_docs_build.sh`,
   `scripts/dev-docker-entrypoint.sh`, and `docker-compose.yml`.

## Before writing code

- Confirm the preconditions in the plan: PRs #1707 and #1711 are merged
  (`gh pr view <n> --repo canonical/hexr --json state`). For PR 3, also confirm
  a `help-docs-v*` and a `developer-docs-v*` release exist. If a precondition
  fails, stop and report.
- Compare every fact in the plan with main. If main differs, report the
  difference and your proposed adjustment, then wait for confirmation.
- Work in a new worktree and branch from up-to-date `upstream/main` (PR 1) or
  from the branch of the pull request below (PRs 2 and 3), at
  `<main-project-path>-worktrees/<task>/`. Do not edit the main checkout or other
  tasks' worktrees. Never copy `LOCAL-DO-NOT-PUSH/` into it.
- Record a baseline: the duration of the `coverage` and `image` jobs from the
  latest main runs (`gh run list`, `gh run view`), and the test command results
  you will rerun later.

## Quality bar

Code quality and maintainability:

- Smallest change that fully delivers the pull request; no unrelated edits.
- One packaging script shared by `ci.yml` and `cd.yml`; no duplicated logic in
  YAML. Prefer a Python script under `scripts/` with unit tests when logic
  branches (fingerprint, version, manifest, skip decision); keep shell for thin
  glue.
- Shell: `set -euo pipefail`, quoted expansions, `mktemp` plus `trap` cleanup,
  clear error messages, non-zero exit on every failure path. Run `shellcheck`
  on changed scripts if available and fix findings.
- Extend `fetch_certification_docs_build.sh` without changing behaviour for the
  existing aliases.
- Comment only what needs clarification. Follow existing naming and layout.

Reliability and safety:

- The image never runs Sphinx after PR 3; `image` runs when `docs-release`
  fails (`needs` plus `if: ${{ !cancelled() }}`) and ships the last release.
- Fail closed when fetching: missing release, missing asset, or checksum
  mismatch fails the job with a clear message.
- Extract into a temporary directory and move into place only after
  validation; reject archive members with absolute paths, `..`, links, or
  devices.
- Releases are idempotent: rerunning a job for the same fingerprint creates
  nothing new; a failed upload leaves no published partial release (create as
  draft, upload, verify, then publish).
- Workflows pass `just pre-commit` including `zizmor --persona=pedantic`:
  least-privilege `permissions` per job, inputs via `env:`, actions pinned by
  commit with a version comment, `persist-credentials: false` unless pushing,
  `concurrency` that never cancels a release in progress.
- `--latest=false` on every docs release; never touch `revNNNN` releases; never
  create, edit, or delete releases or tags by hand.

Performance:

- Build each set once per workflow run; cache uv with `astral-sh/setup-uv`.
- `docs-release` skips build and upload when the fingerprint is unchanged.
- Report `coverage` and `image` job durations before and after (PRs 1 and 3).
- Request handling must not change; if it does, follow "Performance tests" in
  `.kb/testing.md`.

## Tests (red, then green)

- Write failing tests first for new script logic (fingerprint, version
  ordering, manifest, skip decision, tag lookup, checksum, extraction guards),
  following the layout in `.kb/testing.md`. Run them with the documented
  command (`just test-target <dotted.path>` for Django tests).
- PR 1: `docs` job command locally for both sets; `docker compose build
  hexr-test` shows no Sphinx; `just test-target certification.docs` passes.
- PR 2: run the packaging script locally on both sets and inspect the bundles
  and manifests; run the fetch script for `hexr-help` against a test release
  only if one exists, otherwise against a locally built bundle via a test seam.
- PR 3: build `--target hexr` locally with fetched trees; compare `_build`
  trees with the previous image (`docker create`, `docker cp`, `diff -r`).
- Docs view tests delete tracked files under `docs-projects/`; restore them
  with `git checkout` before committing (see `.kb/hosted-documentation.md`).
- Run `just pre-commit` on all changed files before each commit.

## Documentation

- PR 3 updates `.kb/hosted-documentation.md`,
  `developer-docs/how-to/maintain-hosted-documentation.md`, `docs/README.md`,
  `developer-docs/README.md`, and ADR 0003 (release job lives in `cd.yml`).
- Earlier pull requests update docs only where their change makes text wrong.

## Guardrails

- Never run `[confirm]`-guarded `just` recipes or charm setup or integration
  recipes; ask first (see `AGENTS.md`).
- Do not push, open pull requests, or run `gh stack` without explicit
  confirmation. Commit locally with conventional commit messages, using the Git
  author as sole author and no `Co-authored-by` trailer.
- Do not edit `*/_build/` trees or external doc sets.

## Report back

- What changed, file by file, with links.
- Each test and check command with its result (passed or failed).
- Baseline and new job durations where measured.
- Deviations from the plan and why; open questions.
- A pull request description drafted from `.github/pull_request_template.md`,
  stacked on the pull request below it where applicable.

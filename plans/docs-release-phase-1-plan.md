# Phase 1 plan: HEXR docs as GitHub releases

Local reference only. Do not push. Delete after phase 1 ships.

Phase 1 of ADR 0003 (`adr/0003-decouple-docs-delivery.md`): stop building Help
(`docs/`) and Developer (`developer-docs/`) documentation inside Docker images,
and publish them as versioned GitHub releases that the image fetches like the
external doc sets.

## Why

Sphinx runs three times per push to main: the `docs` job, the `coverage` job
(compose target `hexr-test` is the `development` stage, which runs `make docs`),
and the image build (`hexr-docs` stage). The Docker runs install packages with
pip and fail on warnings, so a docs error or an upstream release can fail unit
tests, the image, the charm upload, and every deployment.

Phase 1 builds both sets once, from `uv.lock`, in a `docs-release` job that
publishes releases; the image only downloads them. A docs failure turns the run
red without blocking the image. Serving code, URLs, access rules, and external
sets do not change. The bundles are what phase 2 consumes, whichever serving
design it uses (ADR 0003 per-unit sync or CR151 Swift).

## Preconditions

- PR #1707 merged: workflows consolidated into `ci.yml`, `cd.yml`, `promote.yml`.
- PR #1711 merged: Sphinx Stack 3.0 and Ulwazi. It moves requirements to
  `docs/requirements.txt` (maintained by `docs/_dev/update_sp.py`, used by Read
  the Docs), makes `developer-docs/Makefile` include `docs/Makefile`, keeps the
  `hexr-development-html` target that builds inside the uv `docs` group, and
  swaps `virtualenv` for `python3-venv` in the Dockerfile.
- Re-verify every fact here against main before starting.

## Rules

- Build with `hexr-development-html` inside the uv `docs` group (pinned by
  `uv.lock`). Do not generate or rewrite `docs/requirements.txt`; the `docs`
  group mirrors it by hand.
- The image never runs Sphinx. `image` still runs when `docs-release` fails and
  ships the latest published release.
- External sets keep their current release lookup in phase 1.
- Workflows pass `zizmor --persona=pedantic`: least-privilege `permissions`,
  values through `env:` instead of `${{ }}` inside `run:`, actions pinned by
  commit with a version comment, `persist-credentials: false` unless a step
  pushes.
- Only `cd.yml` creates releases or tags in `canonical/hexr`.

## Flow

```text
ci.yml (pull requests and main)
  docs          build both sets from uv.lock (fail on warning); package bundles
                as a workflow artifact (dry run)
  coverage      development image without Sphinx

cd.yml (push to main, dispatch)
  docs-release  skip when the source fingerprint equals the latest release's;
                else build, package, gh release create --latest=false
  image         needs docs-release, if: !cancelled(); fetches external sets plus
                hexr-help and hexr-developer; builds without Sphinx
  charm         needs image (unchanged)
```

## Bundle contract v1

- Tag `<set>-v<YYYY.MM.DD>.<run_number>`, e.g. `help-docs-v2026.12.10.1873`,
  `developer-docs-v2026.12.10.1873`. Monotonic, sorts with `sort -V`.
- Assets: `<set>-<version>.tar.gz` (root = served tree, the content of
  `_build/`), `<set>-<version>.tar.gz.sha256`, `docs-manifest.json` (also inside
  the archive).
- Manifest: `contract` (1), `set`, `version`, `source_repo`, `commit`,
  `fingerprint`, `built_at`, `sphinx_version`.
- `fingerprint` = git tree ids of `docs` and `developer-docs` + blob id of
  `uv.lock`. Developer docs include `docs/Makefile` and share its configuration,
  so both sets use one fingerprint and release together.
- One packaging script, used by the `ci.yml` dry run and `cd.yml`.

## Fetching

- Aliases `hexr-help` -> `docs/_build`, `hexr-developer` ->
  `developer-docs/_build`, repository `canonical/hexr`.
- Latest version: tags by prefix through `gh api --paginate
  repos/canonical/hexr/git/matching-refs/tags/<prefix>`, highest by `sort -V`,
  confirmed as a published, non-draft release. The repo has 1,400+ `revNNNN`
  charm releases, so list position is unusable.
- Verify the checksum; extract to a temp dir, then move into place.
- `DOCS_VERSION` pins a tag for rollback; exposed as a `cd.yml` dispatch input.
- Fail closed: a missing release or bad checksum fails `image`.

## Image

- Remove the `hexr-docs` stage, its `COPY --from=hexr-docs` lines, and
  `RUN make docs` in `development`; drop packages only the docs build used.
- Remove `docs/_build` and `developer-docs/_build` from `.dockerignore` so the
  fetched trees reach `/code` via `COPY . /code/` at their current paths.
- Pre-build check: both `index.html` exist. Label the image with both tags.
- `scripts/dev-docker-entrypoint.sh` still builds and watches docs, but a failed
  build logs a warning instead of stopping the server.

## Pull request stack

| # | Title | Content | Effort |
|---|---|---|---|
| 1 | `chore(docs): build documentation from locked dependencies` | `ci.yml` docs job and top-level `make docs` use the uv `docs` group and `hexr-development-html`; Sphinx leaves `development`; dev build non-fatal | 1-1.5 pd |
| 2 | `ci(docs): publish HEXR documentation as releases` | packaging script + tests, `ci.yml` dry run, `cd.yml` `docs-release`, fetch aliases, lookup, checksum, pin; image still builds its own docs | 1.5-2 pd |
| 3 | `ci(docs): ship released HEXR documentation in the image` | `image` fetches releases, no Sphinx; update `.kb/hosted-documentation.md`, `developer-docs/how-to/maintain-hosted-documentation.md`, docs READMEs, ADR 0003 (`publish_docs.yml` -> `cd.yml` job) | 1-1.5 pd + validation |

PR 2 must merge and run once on main (first releases exist) before PR 3 merges.

## Verification

- PR 1: `docs` job green; `docker compose build hexr-test` output has no Sphinx;
  Read the Docs preview green.
- PR 2: the dry-run artifact holds both bundles with valid manifests. After
  merge: first main run publishes both releases; a run without docs changes
  skips; the fetch script reproduces `docs/_build` locally; a corrupted checksum
  fails.
- PR 3: image build output has no Sphinx; `_build` trees of the last image built
  with Sphinx and the first built from releases match (`docker create`,
  `docker cp`, `diff -r`) apart from build-time values. A deliberately broken
  page fails `docs` while `coverage` and `image` pass.
- Staging, then production: `/docs/help/`, `/docs/developer/`, a deep page,
  `/docs/help/llms.txt`, theme assets, anonymous login redirect, 403 on developer
  docs without `docs.view_cert_dev_docs`.
- Record `coverage` and `image` job durations before and after. Request handling
  is unchanged, so no new performance test (see `.kb/testing.md`).

## Rollback

- Bad content: revert the docs commit, or dispatch `cd.yml` with `DOCS_VERSION`
  pinned to the previous tag, then deploy.
- Broken release mechanics: revert PR 3; the image builds its own docs again.
  PRs 1 and 2 are safe to keep.

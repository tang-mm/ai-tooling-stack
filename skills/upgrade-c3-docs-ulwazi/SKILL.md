---
name: upgrade-c3-docs-ulwazi
description: Upgrade a documentation set that C3 (certification.canonical.com) hosts to Sphinx Stack 3.0 and the Ulwazi theme. Use when asked to update, migrate or re-base a docs directory (HEXR docs/ or developer-docs/, certification-ops, certification-docs, medic, zapper, or any other repo whose build C3 serves under /docs/) onto the latest Sphinx Stack or Ulwazi, or to find upgrade gaps first.
---

# Upgrade a C3-hosted docs set to Sphinx Stack 3.0 and Ulwazi

C3 doesn't link to built docs. `BaseDocsView` (`certification/docs/views.py` in
`canonical/hexr`) reads each built HTML page and inserts it into the C3 page
(`certification/templates/docs/docs_index.html`), which supplies the C3 header,
footer, tracker and global Vanilla CSS. Every decision below follows from that.

Worked examples: `canonical/hexr` #1711 (`docs/` and `developer-docs/`) and its
stacked PR (C3 CSS), and the certification-ops `docs/` upgrade.

## Working rules

- Plan first and wait for confirmation. The plan lists the steps, the
  decisions and options considered, and the tests and benchmarks that apply,
  each with an estimated run time. Then work one step at a time and report
  after each.
- Don't push, open PRs, or comment on remotes unless asked. Print the commands
  instead.
- Work in a dedicated worktree and branch off the latest default branch. Never
  `git add -A` a whole directory without checking `git status` first: untracked
  user files (for example `docs/clipboard`) get swept into commits.
- Ask before running a benchmark, and only once the implementation is done.

## Sources of truth

Read these each time; the Stack changes between releases.

- Stack template: `canonical/sphinx-docs-starter-pack` (also `canonical/sphinx-stack`).
  Take files from the latest `main`, not the `3.0` tag: the tag shipped
  `_dev/version` as `2.0` (fixed later in `main`).
- Stack docs: `how-to/update-sphinx-stack/` (`legacy-sphinx-stack` for
  `.sphinx/` and `custom_conf.py` projects, `new-sphinx-stack` for
  `canonical_sphinx` projects) and `how-to/configure-ulwazi`.
- Ulwazi configuration: https://documentation.ubuntu.com/ulwazi/content/configuration/.
  Check PyPI for the current release before pinning (`ulwazi~=1.0`).

## Phase 1: Assess (no edits)

1. Identify the starting point: `.sphinx/` and `custom_conf.py` (legacy), or
   `canonical_sphinx` in `extensions` (extension-based), or plain Furo.
2. Inventory customisations: `html_context`, templates (`base.html`,
   `page.html`, `footer.html`), CSS and JS, redirects, extra extensions, extra
   Makefile targets, wordlists, workflows, RTD config, and any other doc set in
   the same repo that shares files through symlinks (`ls -la <dir> | grep ->`).
3. Scan content for features removed in 3.0: `{tabs}`, `{group-tab}`,
   `{tab}`, `{filtered-toctree}`, `:none:`, `ubuntu-images`, contributor
   listing, `sphinx_reredirects` and a `redirects = {...}` dict.
4. Find every consumer of the build: Dockerfile stages, dev-container scripts,
   CI workflows, `pyproject.toml` dependency groups, release workflows.
5. Report the gaps and the plan.

## Phase 2: Upgrade

### Stack files

- Copy `_dev/`, `Makefile`, `.gitignore`, `redirects.txt` and `requirements.txt`
  from the starter pack `main`. Append project extras to `requirements.txt`
  under a `# <project> requirements` heading.
- Keep project Makefile targets after the Stack targets, marked as project
  additions (HEXR keeps `hexr-development-html`, which builds with the active
  environment for the dev container).
- Delete `.sphinx/`, `custom_conf.py`, cheat sheets, `make.bat`,
  `.wordlist.txt` and `.wokeignore`. Update `.dockerignore` and the root
  `.gitignore` for `.venv/`, `_dev/.doctrees/` and `_dev/styles/`. `_dev/styles`
  and `_dev/vale.ini` are downloaded by `make spelling`, `woke` and `vale`, and
  are gitignored by design.

### `conf.py`

Start from the Stack `conf.py` and port values; don't patch the old file.

- `html_theme = "ulwazi"`, the Stack `extensions` list, plus project extras
  such as `sphinxcontrib.mermaid`. With Mermaid, set `mermaid_height = "auto"`
  instead of CSS (the default fixed height is 500 px).
- Append "documentation" to `project`, `html_title = project`, and
  `copyright` = year only.
- `html_context`: `github_url`, `repo_folder`, `feedback`, `logo_*`, `author`,
  `license`, `footer`. Add `default_source_extension: ".md"` for MyST sets.
- `html_baseurl` = the C3 URL of the set (for example
  `https://certification.canonical.com/docs/help/`).
- Redirects: `rediraffe_redirects = "redirects.txt"` and
  `rediraffe_dir_only = True`.
- Linkcheck: ignore links that need a login (private GitHub repos, Launchpad
  bugs, internal docs). Don't use regexes like `https://|base_url|` unescaped:
  `|` matches every URL.
- If the image build has no `.git`, add
  `suppress_warnings = ["git.subprocess_error"]`, or the strict build fails.
- Port any JavaScript that a removed template carried (HEXR moved its
  `|base_url|` link rewrite from Furo `base.html` to `_static/base-url-links.js`).

### Several doc sets in one repo

Reuse one set instead of copying files:

- Symlink `requirements.txt`, the wordlist, `_static/`, `_templates/`, and each
  tracked file in `_dev/` to the main set. Keep `_dev/` itself a real
  directory: each set needs its own doctrees and Vale downloads. Keep
  `.gitignore` real: git ignores a symlinked `.gitignore`.
- `Makefile`: `include ../docs/Makefile` after the values that differ (port).
- `conf.py`: `exec` the main `conf.py`, then set the values that differ
  (project, `repo_folder`, `html_baseurl`, `llms_txt_description`).

### Wordlist

Spelling moves from aspell (GB) to Vale (US), which reads only
`.custom_wordlist.txt`. Keep the existing lines, append only the words that
`make spelling` flags, and share one list across sets. Put this in its own
commit; it is noisy.

### C3 integration

What the project owns, at build time:

- `_templates/sections/header.html`: only
  `<a href="#content" class="p-link--skip">Jump to main content</a>`. This
  removes the theme banner, Resources menu and the Google Tag Manager include;
  C3 has its own tracker.
- `conf.py`: an `html-page-context` handler that drops `_static/js/header-nav.js`,
  `_static/js/dropdown.js` and `_static/js/product_menu.js`. They bind the same
  handlers as the C3 header script, so the C3 menus open and close on one click.
- `_templates/sections/footer.html` and `html_context`: the project decides its
  footer (licence, last updated). Ulwazi's footer doesn't render
  `last_updated`; add it in the override if wanted.
- CSS only for its own content.

What C3 owns: `certification/static/css/docs-custom-vanilla.css`, loaded in
the C3 `head` for pages that contain `class="l-docs` (Ulwazi markup). It keeps
the C3 header in one row with its font and logo padding, keeps C3 dropdowns
above code-block copy buttons, and applies the dark theme to the docs area
only, keyed on `html.is-dark` (Ulwazi sets it on `html` before the first
paint, and on `body` only after `DOMContentLoaded`; keying on `body` flashes
the light theme on every page load). Fix theme conflicts there, not in the
doc sets. Don't add the Stack's cookie banner CSS and JS.

### Dependencies, Docker and CI

- Mirror `requirements.txt` in any uv dependency group that builds the docs,
  then `uv lock`.
- Dockerfile: `python3-venv` replaces `virtualenv`; drop the woke binary.
- CI: follow the Stack workflow (`actions/setup-python` with a pip cache keyed on
  `requirements.txt`, `fetch-depth: 0`), but take the Python version from the
  project (Ulwazi needs 3.11.5 or later; the Stack still pins 3.10). Keep job
  names unless branch protection is updated too.

### Commit layout

1. Upgrade the main set (Stack files, `conf.py`, README).
2. Upgrade each further set (sharing setup).
3. Share one spelling wordlist.
4. `fix(docs)`: header and footer overrides and the header-script filter.
5. Dependencies, then Docker, then CI.

The C3 stylesheet goes in a separate HEXR PR stacked on the upgrade, because it
changes a page the request serves and needs the docs benchmark.

## Phase 3: Verify

Propose these with estimates in the plan; run them when confirmed.

| Check | Command | Time |
| --- | --- | --- |
| Strict build, each set | `make clean-doc && make html` | 1-2 min each; first run adds ~2 min for the venv |
| Spelling, inclusive language | `make spelling`, `make woke` | under 1 min each |
| Links | `make linkcheck` | 1-3 min |
| Image build | `docker build --target hexr-docs .` | 6-8 min |
| HEXR docs view tests | `manage.py test certification.docs.tests.test_views.HelpViewTests ...` | 1 min, plus a database |
| Docs benchmark (HEXR, `production`) | `just benchmark production` before and after | about 11 min per run, mostly seeding |
| C3 rendering | see `references/c3-verification.md` | 10 min |

- A CSS-only change doesn't trigger an incremental rebuild ("no targets are out
  of date"). Run `make clean-doc` first.
- If the pip mirrors time out, build with the uv docs group through the
  project's dev target instead of `.venv`.
- Avoid the Programmes and Project docs view tests on a shared checkout: their
  teardown removes `certification-docs/` and `docs-projects/` trees.
- Code-quality findings in Stack-owned files (`_dev/update_sp.py`,
  `markdown_http_base` in `conf.py`) are false positives or upstream issues;
  dismiss them rather than editing Stack files.

## Report

Finish with: the commits, the commands run and their results, the decisions
that need a human (licence, CI job names, hosting URL), what wasn't verified,
and the push and PR commands for the user to run.

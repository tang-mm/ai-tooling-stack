---
name: upgrade-sphinx-stack-ulwazi
description: Upgrade a documentation set built on the Canonical Sphinx Stack (starter pack 1.x/2.x, canonical-sphinx, Furo) to Sphinx Stack 3.0 with the Ulwazi theme. Use when asked to update, migrate or re-base a docs/ directory onto the latest Sphinx Stack or Ulwazi, to find upgrade gaps first, or when a docs set is embedded or served by another application (such as HEXR/C3) that supplies its own header.
---

# Upgrade a docs set to Sphinx Stack 3.0 and Ulwazi

Reference upgrade: `canonical/certification-ops`, `docs/`, from Stack 1.3.0 to 3.0. Use it as a worked example.

## Sources of truth

Read these first. Do not rely on memory, because the Stack changes between releases.

- Stack template: `canonical/sphinx-stack` (local clone, for example `sphinx-docs-starter-pack`). Check out the target tag, for example `3.0`.
- `docs/release-notes/3.0.rst`, `how-to/update-sphinx-stack/new-sphinx-stack.rst` (Stack 1.3 and later) or `legacy-sphinx-stack.rst` (1.2 and earlier), and `how-to/configure-ulwazi.md` in the Stack documentation.
- Ulwazi configuration reference: https://documentation.ubuntu.com/ulwazi/content/configuration/
- Version map: Stack 3.0 ships `ulwazi~=1.0`. There is no "0.40". Python 3.10 and `requirements.txt` are deprecated for Stack 4.0 (it moves to `pyproject.toml`).

## Phase 1: Assess (do this before editing anything)

1. Work from a fresh branch off the default branch. The checked-out branch may be stale, so re-read the files on the branch you will actually change.
2. Identify the starting stack: `docs/.sphinx/version` or `docs/_dev/version`, whether `canonical_sphinx` is in `extensions`, and `requirements.txt`.
3. Inventory customisations: `html_context`, `templates_path` and `html_static_path` overrides, custom CSS and JS, `redirects`, extra extensions, extra Makefile targets, workflows and the RTD config.
4. Scan all content, including symlinked or included sub-project docs outside `docs/` (check `ls -la docs | grep ->`), for features removed in 3.0:
   - `{tabs}`, `{group-tab}` and `{tab}` (sphinx-tabs)
   - `{filtered-toctree}` and `toc_filter_exclude`
   - `:none:` role, `ubuntu-images` directive, contributor listing
   - `sphinx_reredirects` and a `redirects = {...}` dict
5. If the docs are served or embedded by another application, read how it consumes the build output. This is the biggest risk, so find the serving code and template.
6. Report the gaps to the user before changing anything.

## Phase 2: Upgrade

1. **Stack files.** Take them from the target tag:
   - `docs/_dev/` (replaces `.sphinx/`, which is deleted along with its old venv), `docs/Makefile` and `docs/.gitignore`.
   - `docs/requirements.txt`. Append project extras under a `# <project> requirements` heading. Keep the Stack's pins.
   - Keep `.custom_wordlist.txt`. The venv moves to `docs/.venv`.
2. **`conf.py`.** Start from the Stack 3.0 `conf.py` and port project values over. Do not patch the old file.
   - `html_theme = "ulwazi"`, with the Stack 3.0 `extensions` list. Drop `canonical_sphinx`, `notfound.extension` and the removed extensions. Keep project extras (for example `sphinxcontrib.mermaid`).
   - Append "documentation" to `project` and set `html_title = project`.
   - `html_context` has only: `github_url`, `repo_folder` (used by the edit and view source links), `feedback`, `logo_*`, `author`, `license` and `footer`. Add `default_source_extension: ".md"` if the docs are Markdown. Drop `product_page`, `display_contributors` and `github_issues`. Keep `logo_*`, `author`, `license` and `footer` even when the header and footer are overridden, because they document the project.
   - Set `copyright` to the year only, because Ulwazi appends `author` itself.
   - Replace `redirects` with `rediraffe_redirects = "redirects.txt"` and `rediraffe_dir_only = True`.
   - Set `html_baseurl` to the real hosting URL, and keep sitemap, `sphinx-llm` and linkcheck settings.
   - If `myst_enable_extensions` is set, it replaces the MyST defaults. This was also true before, so keep it as is.
   - Remove `rst_epilog` includes that only serve `.rst` files, `yaml` and `discourse_prefix` workarounds, and stale `.sphinx/_static` and `.sphinx/_templates` paths.
3. **Redirects → `redirects.txt`.** The format is `"old/path/" "new/path/"`, relative to the docs root, and the target can also be an `https://` URL.
   - Generate the file from the old dict programmatically. Duplicate dict keys silently kept the last value, so re-check each one. Leading `/` in a target is accepted.
   - `sphinx_reredirects` silently overwrote real pages and accepted dead targets. `sphinx-rerediraffe` warns `(broken)` if the source page still exists or if the target doesn't exist, and the strict build fails. For each warning, decide which entry is stale. If a real page exists at the source, drop the redirect. If the target was moved again, retarget the redirect. Don't recreate pages to satisfy the check.
   - Section anchors are not supported.
4. **Tabs → sphinx-design.** Convert `{tabs}` to `{tab-set}` and `{group-tab}` or `{tab}` to `{tab-item}`, keeping the fence lengths and nesting.
   - For tabs that were synced across sets (the same label in several sets), add `:sync: <key>` right after the `{tab-item}` line, followed by a blank line.
   - Headings and nested directives inside `{tab-item}` work.
   - Do this in the sub-project docs too.
5. **Header and footer override for hosts that supply their own.** Follow the Stack guide "Use custom HTML templates": set `templates_path = ["_templates"]`, and mirror the theme paths in `docs/_templates/sections/`. Ulwazi's `sections/header.html` contains the banner, the Resources menu, the Google Tag Manager include (`components/analytics.html`) and the skip link. Override it with only the skip link (`<a href="#content" class="p-link--skip">Jump to main content</a>`), which removes the other three. The host supplies its own analytics, so don't keep the include. Override `sections/footer.html` with an empty template. Don't add the Stack's cookie banner CSS/JS.
   - If the host embeds the built page in its own page, which loads the global Vanilla CSS, do not just delete the old host-compatibility CSS. Furo selectors (`aside.toc-drawer` and similar) no longer match, but Ulwazi bundles its own Vanilla, and its global rules reach the host header. Write a new `_static/custom-vanilla.css`, add it with `html_static_path` and `html_css_files`, and carry over each old rule with its Ulwazi equivalent (see `docs/_static/custom-vanilla.css` in the reference upgrade).
   - Ulwazi's `dropdown.js` binds the same `.p-navigation__item--dropdown-toggle [aria-controls]` handlers as the host header script, so each click opens and closes the host menus again. Drop `header-nav.js`, `dropdown.js` and `product_menu.js` from `script_files` in an `html-page-context` handler when the header is overridden.
6. **Workflows.** Replace `automatic-doc-checks.yml` with the Stack's self-contained version. The required job names change (for example "Documentation / Spelling check"), so tell the user to update branch protection. Keep project-specific doc workflows (build, release) and check they still call `make install` and `make html` from `docs/`. Add the markdown-lint workflow only if the docs pass `make lint-md`.
7. **Docs and housekeeping.**
   - Update `docs/README.md` and the AI instruction files (`CLAUDE.md` and similar). Describe the theme, the redirects file and the header override.
   - Delete `.wokeignore` (woke now runs through Vale) and the unused RTD config if RTD isn't used.
   - Spelling is now US English via Vale, where it was GB English via aspell.

## Phase 3: Verify

Build into a clean directory. A stale `_build` produces false "already exists" redirect warnings. Exclude any untracked work-in-progress files with `-D exclude_patterns=...` rather than moving them.

```bash
cd docs
make html DOCS_BUILDDIR=/tmp/build SPHINX_OPTS="-d /tmp/doctrees"   # strict: fails on warnings
make woke
make spelling
make linkcheck
```

Then check the output:

- `grep -c googletagmanager` on `index.html`, `404/index.html`, `search/index.html` and a long page gives 0 when the header is overridden.
- No `<header>`, no `<footer>` (other than the host's) and no external `http` assets in the page.
- Serve it (`python3 -m http.server`) and look at it in a browser at desktop and mobile widths: sidebar offset, hamburger toggle, tabs and tab sync, mermaid diagrams, images and the 404 page.
- `redirects`: the generated redirect pages exist, for example `github-runners-docs/index.html`.
- Build with the host application's template if one wraps the output. For HEXR/C3, wrap the built page in `certification/views/templates/base-vanilla.html` and `header-vanilla.html` from `canonical/hexr` with the Vanilla CSS version that C3 loads. Compare the computed styles of the header with and without the docs CSS at 1400, 1100, 800 and 400 px, open every header dropdown, and toggle the dark theme.

## Common pitfalls

- A stale checked-out branch gives the wrong baseline. Re-inspect after switching branch.
- The Stack's Vale-based checks follow symlinked docs, but check the file count in the Vale summary.
- The feedback link text reads "<project> documentation documentation". That's cosmetic and comes from Ulwazi appending the word to `project`.
- `html_baseurl` produces `.../index.html` canonical links with `dirhtml`. That's expected.
- `sphinx-llm` adds `llms.txt`, `llms-full.txt` and `.md` copies of pages to the build output.
- `make html` fails on any warning, so untracked or draft pages with no toctree entry must be excluded or committed with an entry.
- Linkcheck can fail on bot-blocking hosts (for example `git.launchpad.net` returns 403). Add them to `linkcheck_ignore` as the project already does for similar hosts.

## Report format

Finish with: what changed (by phase), the commands run with their results, items needing a human decision (host integration, required check names, hosting URL), and anything not verified.

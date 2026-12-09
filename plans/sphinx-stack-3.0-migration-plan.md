# Sphinx Stack 3.0 + Ulwazi migration plan (certification-docs), revision 3

Inputs: repo assessment, sphinx-stack 1.5-3.0 release notes, sphinx-stack-docs upgrade guides,
Ulwazi/sphinx-config-options/sphinx-llm source, skill `upgrade-c3-docs-ulwazi`, HEXR worktree
`docs-ulwazi-c3-css` (branch `cdoc-417-ulwazi-c3-css`).

User requirements: strict public/partner separation (incl. sitemap and LLM output); PDF keeps the
current LaTeX template; `reuse/` is kept.

## 1. How C3 serves this repo (drives every decision)
- HEXR `BaseDocsView` reads each built HTML page and embeds it in the C3 page (C3 header, footer,
  tracker, Vanilla CSS). Ulwazi pages are detected by `class="l-docs` (`is_ulwazi`), so Furo and Ulwazi
  builds can coexist during rollout.
- `/docs/programmes/...`: ONE URL space. Anonymous -> `certification-docs/_build/html/public`;
  any authenticated user -> `_build/html/partner`. Responses `Vary: Cookie` (tested in HEXR).
- A raw-file route serves ANY file with an extension from the selected tree at its exact path
  (`.md`, `llms*.txt`, `sitemap.xml`, `searchindex.js`, `objects.inv`, `_sources/*`, assets).
  => every byte in the public tree is public.
- `/docs/projects/`: `docs-projects/_build/all` (perm `view_all_project_docs`) or
  `docs-projects/_build/<slug>` (per-project access check). `/docs/process/`: perm `view_cert_dev_docs`.
- `/docs/programmes/pdf/<path>.pdf`: served from `certification-docs/_build/pdf` with NO auth check.
- Release gate: HEXR #1711 (Stack 3.0/Ulwazi for help/developer docs) is OPEN; the C3 stylesheet
  `certification/static/css/docs-custom-vanilla.css` is in the stacked branch `cdoc-417-ulwazi-c3-css`.
  Do not bump `docs_version` in HEXR to an Ulwazi build of certification-docs before both are deployed.

## 2. Findings
Stack/theme:
- Starter pack 1.3.0, extension-based (`canonical_sphinx`), Sphinx 7.4.7, local Python 3.10.12.
  Ulwazi needs Python >= 3.11.5. Take Stack files from sphinx-stack `main`, not the `3.0` tag
  (tag shipped `_dev/version` = 2.0).
- 3.0 removals hitting this repo: `sphinx-tabs` (1 file), `filtered-toctree` (load-bearing: partner and
  per-project filtering -> keep, pin explicitly), `sphinx_reredirects` (`redirects = {}` -> drop),
  contributor-listing, last-updated-by-git, ubuntu-images (unused). `:none:` unused.
- Legacy files to delete: `.sphinx/` (after move to `_dev/`), `make.bat`, `doc-cheat-sheet.rst`,
  `.sphinx/.wordlist.dic`, `.sphinx/spellingcheck.yaml`, `.wokeignore`.
- Current `.sphinx/_templates/header.html` is an empty Furo override -> replaced by the Ulwazi
  `_templates/sections/header.html` (skip link only).
- `.github/copilot-instructions.md` (untracked) references a non-existent `custom_conf.py`.

Custom extension (`config-cert:option`):
- Submodule -> fork `tang-mm/canonical-sphinx-extensions`, branch `custom-config-option-cert`
  (6 commits on upstream 9323a45, Jan 2024); pinned SHA only exists on the fork while `.gitmodules`
  points at deprecated `canonical/canonical-sphinx-extensions`.
- Delta: 1 file (~130 lines) + 5 CSS lines: 21 Checkbox fields, `:summary:`, no Key row,
  domain `config-cert`, index dedupe + skip excluded docs. Only consumer: `scripts/generate_test_guide.py`.
- Upstream `sphinx-config-options` 0.1.1 hardcodes domain `config`, `shortdesc`, Key row in `run()`.
- Its CSS uses `--color-orange` (not defined by Ulwazi); must also work in dark theme (`html.is-dark`).

Separation (current state):
- `canonical_sphinx` silently forces `html_copy_source = False`; Ulwazi does not -> after the switch
  `_sources/iot/index.rst.txt` (with `.. only:: partner` text) would be public.
- `html_baseurl` = "/" -> sitemap has `/MANUAL/...` URLs.
- Public/partner share `-d .sphinx/.doctrees`.
- Denylist model (`custom_excludes_partner`, `include_patterns=['**']`): any new .rst/.md is public
  by default (local public build already contains `.claude/*`, drafts, `odm/`; untracked, so CI is clean).
- sphinx-llm Markdown subprocess re-reads conf.py, forwards custom tags (`partner`, project tags) and
  env (`PROJECT`) -> `only::` and tag-driven excludes apply; to be verified by the leak gate.
- EXISTING LEAK (code-level, verify on staging): partner PDFs `iot/Self-Test_Guide_ODM_*`,
  `iot/Coverage_Guide_ODM_*` are written to `_build/pdf/iot/` next to public PDFs, and HEXR
  `download_pdf` has no auth check -> downloadable anonymously at `/docs/programmes/pdf/iot/<name>.pdf`.

PDF:
- Ulwazi doesn't set any `latex_*`; but the current template comes from `canonical_sphinx`:
  `latex_engine = "xelatex"`, `latex_show_pagerefs`, `latex_show_urls = "footnote"`,
  `latex_table_style`, `latex_elements` from `theme/PDF/latex_elements_template.txt`, and assets copied
  to the LaTeX outdir (Ubuntu fonts, `front-page-light.pdf`, `normal-page-footer.pdf`,
  `Canonical-logo-4x.png`, LICENCE.txt).

## 3. Decisions
D1 Custom extension -> in-repo package subclassing pinned `sphinx-config-options~=0.1`
   (override directive `run()`, index `generate()`, domain `name = "config-cert"`); keep
   `config-cert:option` + `:summary:` (generator/generated RST unchanged); own CSS for light + dark;
   pytest smoke test; remove submodule. Optional upstream PR to make `ConfigOption` configurable.
   Rejected: keep fork (fragile, deprecated base); full vendored copy (silent drift); upstream
   `config:option` + body field list (visual change, index KeyError on excluded duplicates).
D2 Separation:
   - `html_baseurl`: same for public and partner = `https://certification.canonical.com/docs/programmes/`;
     projects `.../docs/projects/<slug>/` (and `/docs/projects/` for `all`); process `.../docs/process/`.
     `markdown_http_base`, `ogp_site_url` follow.
   - Explicit `html_copy_source = False`, `html_show_sourcelink = False`.
   - Public build uses an allowlist (`include_patterns`); partner adds its own; always exclude
     `.claude/`, `_dev/`, `.venv*`, root working notes.
   - Separate output + doctree dirs per tree (`_dev/.doctrees/{public,partner,projects-<tag>,process}`).
   - Sitemap and llms.txt / llms-full.txt / .md generated per tree from that tree only; the public tree's
     copies are the only ones anonymous users and crawlers can reach.
   - Leak gate `scripts/check_audience_leaks.py` (CI, after builds): scan EVERY file in the public tree
     for partner-only docnames and sentinel text from `only:: partner` blocks; scan each per-project tree
     for other projects' docnames (searchindex, objects.inv, llms-full.txt, sitemap).
   - PDFs: write partner PDFs to `_build/pdf/partner/<subdir>/`, update partner-page links; HEXR:
     require authentication for `pdf/partner/...` in `download_pdf` + test. Ship ahead of the migration.
D3 PDF: vendor canonical-sphinx 0.5.x LaTeX template + assets (e.g. `styles/pdf/`), apply the 4 latex
   values + `latex_elements` for latex builders only, copy assets on `builder-inited`; keep
   `scripts/pdf_latex_config.py`, `custom_config_overrides`, Makefile PDF targets. Don't load
   `sphinx_modern_pdf_style` (avoid Ulwazi `modern_pdf_options` defaults).
D4 `reuse/` kept; `rst_epilog` includes carried over.
D5 C3 integration (per skill): `_templates/sections/header.html` = skip link only (drops theme banner,
   Resources menu, GTM); `html-page-context` handler removes `_static/js/header-nav.js`,
   `_static/js/dropdown.js`, `_static/js/product_menu.js`; footer override decides licence/last updated;
   no Stack cookie-banner CSS/JS; theme conflicts fixed in HEXR `docs-custom-vanilla.css`, not here;
   `cert-doc.css` only for own content (current rules target Furo drawers -> rewrite/drop).
D6 Multiproject stays (single conf.py with `PROJECT=` env); no symlinked doc-set layout needed.

## 4. Phases and effort (person-days)
| # | Phase | Effort |
|---|-------|--------|
| 0 | Dedicated worktree/branch; Python 3.11.5+ env; snapshot current outputs (public, partner, projects all + sample, process, PDFs) | 0.5 |
| 1 | Extension migration (D1) on current theme | 1.5-2.5 |
| 2 | PDF partner split + HEXR auth check (D2, PDF part) - ship first | 0.5-1 |
| 3 | Separation hardening (D2) incl. leak gate | 1.5-2 |
| 4 | Stack files from `main`: `_dev/`, `.venv`, Makefile (Stack targets + project targets appended), requirements (+ project section), `.gitignore`, `redirects.txt`, RTD, Dockerfile; delete legacy files | 1.5-2 |
| 5 | conf.py rebuilt from Stack conf.py; Ulwazi + C3 integration (D5); 3.0 deltas; config-cert dark-theme CSS | 2-3 |
| 6 | PDF template vendoring (D3) + PDF diff | 0.5-1 |
| 7 | Wordlist (Vale US) - own commit | 0.25-0.5 |
| 8 | CI: Python 3.11.5+, pip cache on requirements, `fetch-depth: 0`, `submodules: false`, path filters `_dev/**`, leak gate; keep job names | 1 |
| 9 | Verification (section 6) + staging release via HEXR | 2-2.5 |
| 10 | Update skills (`.claude/commands`), copilot-instructions, extension README | 0.5 |
|   | **Total** | **~12-16.5** (approx. 3 weeks calendar incl. reviews and HEXR dependency) |

## 5. Commit / PR layout
- PR A: SKIPPED (user decision, 2026-12-04). Partner PDF exposure finding kept for reference only.
- PR B: config-cert extension + submodule removal (current theme). Detailed plan:
  `pr-b-config-cert-extension-plan.md`. Preferred route: upstream U1 (bug fixes) + U2
  (`config_options_fields`, `config_options_show_key_row` conf values) in canonical/sphinx-config-options,
  then PR B "thin" (no local code). Fallback after ~2 weeks without an upstream release: local subclass
  extension `_ext/cert_config_options` (prototype: `pr-b-spike-extension.py`).
  Status: plan recorded only; no code changes (user decision, 2026-12-04).
- PR C: separation hardening (allowlist, copy_source, per-tree doctrees, baseurl, leak gate).
- PR D: Stack 3.0 + Ulwazi, commits: (1) Stack files + conf.py; (2) wordlist; (3) `fix(docs)` header/footer
  overrides + header-script filter; (4) PDF template vendoring; (5) deps, Docker, CI.
- PR E: docs/skills.
- Release: after HEXR #1711 + C3 CSS PR are deployed, tag certification-docs release -> HEXR
  `docs_version` bump -> staging check -> production.

## 6. Verification (estimated run time)
| Check | Command | Time |
|---|---|---|
| Strict builds | `make clean-doc && make html-public html-partner html-certification-process` + `make html-projects TAG=all` and one project tag | 2-4 min each; +2 min first venv |
| Leak gate | `python3 scripts/check_audience_leaks.py` | <1 min |
| Spelling / inclusive language / style | `make spelling`, `make woke`, `make vale` | <1 min each |
| Links | `make linkcheck` (escape `|` in ignores; ignore login-only C3 links) | 1-3 min |
| PDFs | `make pdf` + size/visual diff vs baseline | 10-20 min |
| Extension unit test | `pytest` on the smoke project | <1 min |
| C3 rendering | stand-in C3 page (skill `references/c3-verification.md`) at 1400/1100/800/400 px, dark-theme flash, config-cert cards | 10-15 min |
| HEXR tests | `manage.py test certification.docs.tests.test_views` PDF/programmes cases (NOT on a shared checkout: teardown deletes `certification-docs/` and `docs-projects/`) | 1 min + DB |
| Staging | anonymous vs logged-in: pages, `sitemap.xml`, `llms.txt`, `.md`, partner PDF URL -> 302/403 | 15 min |

## 7. Risks
- Python 3.11.5+ everywhere (local venv is 3.10).
- `sphinx-config-options` pins `sphinx~=7.0`; keep Sphinx 7.x and check Ulwazi compatibility.
- HEXR dependency (#1711 + C3 CSS) gates the release.
- Partner leakage via raw-file route -> mitigated by allowlist, copy_source off, leak gate.
- PDF changes if canonical-sphinx template isn't fully vendored -> PDF diff.
- Many untracked files in the working tree (`odm/`, `WORKTREE.md`, notes): never `git add -A`.
- Ulwazi 1.0.x is young: pin, report issues upstream.

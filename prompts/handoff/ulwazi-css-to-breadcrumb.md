# Handoff: Ulwazi dark-theme CSS work to the breadcrumb session

Paste this into a new chat in the hexr repo. Read-only until you have confirmed the plan with me.

## Context

- hexr hosts several Sphinx doc sets inside the C3 page (`certification/templates/docs/docs_index.html`).
- Ulwazi-themed doc sets have no doc set title, so a breadcrumb is being added in branch `cdoc-425-docs-breadcrumb` (worktree `docs-breadcrumb`).
- A separate branch, `cdoc-415-ulwazi-c3-css` (stacked on `cdoc-417-upgrade-sphinx-ulwazi`), handles the dark theme and header CSS. Both branches touch `docs_index.html` and `certification/docs/views.py`.

## Design decisions already made in the CSS branch

- The docs area is wrapped in a `.c3-docs-main` element. The wrapper is full width, so in dark mode the breadcrumb row is dark as well.
- The C3 header must stay intact on Ulwazi pages.
- Dark theme is applied to the docs area only, not site-wide.
- Header and dropdown backgrounds follow Ulwazi dark: `#202020` (`--vf-color-background-alt`). The page body is `#262626`.
- No per-doc-set theme flag, no inline head script, and no theme detection in `views.py`. I rejected that approach as over-complicated.
- Furo doc sets must stay unaffected.

## Your task

1. Compare the breadcrumb branch with the CSS branch and list the conflicts in `docs_index.html`, `views.py` and the tests.
2. Place the breadcrumb in a C3 `.row`, left-aligned like other C3 pages, inside the `.c3-docs-main` wrapper.
3. Check the breadcrumb renders correctly in both light and dark mode.
4. Propose a merge order, and write the plan before editing anything.

## Open issue, not solved

When switching pages in dark theme there is still a flash of white background. Don't fix it as part of this task.

## Rules

- Keep the two branches' commits granular, with concise messages, and keep breadcrumb details out of the CSS branch.
- Don't push, don't edit remote PR descriptions, and don't commit without my approval.
- Use the author configured in Git. No `Co-authored-by` trailer.

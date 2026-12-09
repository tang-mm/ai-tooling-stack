# Verify a docs set inside C3

Read this from `SKILL.md`, Phase 3. It checks the pages the way C3 shows them,
without a full HEXR stack.

## Stand-in C3 page

Serve the build through a small server that wraps every HTML page in a C3-like
page: Vanilla CSS at the C3 version
(`certification/views/templatetags/vanilla.py`), `<body class="is-paper">`, a
`<header id="navigation" class="p-navigation is-dark">` with a few
`p-navigation__item` links, the page content, a footer, and
`certification/static/css/docs-custom-vanilla.css` in the `head`.

```python
PAGE = """<!DOCTYPE html><html lang="en"><head><meta charset="utf-8">
<link rel="stylesheet" href="https://assets.ubuntu.com/v1/vanilla_framework_version_<VERSION>.min.css">
<link rel="stylesheet" href="/__c3/docs-custom-vanilla.css">
</head><body class="is-paper"><div class="l-site">
<header id="navigation" class="p-navigation is-dark">...</header>
<div id="main-content">{content}</div><footer>C3 footer</footer>
</div></body></html>"""
```

Serve `/__c3/docs-custom-vanilla.css` from the HEXR checkout, and everything
else from the build directory. A real C3 (`manage.py runserver` with a
development database) works too, but it needs a login.

## Checks

At 1400, 1100, 800 and 400 px:

- `#navigation` is one row (56 px high) with `flex-direction: row` from
  1036 px, the Ubuntu font, and the C3 logo padding.
- The C3 dropdowns open and render above the docs content.
- No `<header>` or `<footer>` from the theme, no `googletagmanager`, no
  `js/dropdown.js` in the page.
- `https://|base_url|` links (HEXR only) point to the C3 origin.
- Mermaid diagrams fill the content width.
- The docs drawer opens at mobile width.

## Dark theme flash

Set `localStorage["ulwazi-theme"] = "is-dark"`, then hold the page before
`DOMContentLoaded` by delaying `theme-toggle.js` with a browser route (a
server-side delay is bypassed by the cache):

```js
await page.route('**/theme-toggle.js*', async r => {
  await new Promise(res => setTimeout(res, 5000));
  await r.continue();
});
page.goto(url).catch(() => {});
await page.waitForSelector('.l-docs', {state: 'attached'});
```

While `document.readyState` is `loading`, `.l-docs` must already have the dark
background (`rgb(38, 38, 38)`) and white text, and `#navigation` must keep its
C3 colour. Then toggle the theme both ways after load.

## Tips

- Block web fonts (`page.route(/\.(woff2?|ttf)(\?|$)/, r => r.abort())`) when
  external font requests stall page loads.
- Open a fresh browser page after a test that delayed a script; the old page
  may stay stuck on that navigation.

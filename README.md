# FlexRT website

Static site for the FlexRT radiative transfer code (Cain & D'Aloisio). Plain HTML and one stylesheet, no build step,
same approach as the personal site (`../ccain002.github.io`). Plan: `../flexrt_site_plan.md`.

**Status (12 Dec 2026):** skeleton only. Every page is marked "under construction" and holds dashed "Coming soon"
boxes (`<p class="placeholder">`) that say what each section will contain. Not yet on GitHub: the hosting choice
(project repo, GitHub organization, or custom domain) is still open.

## Files
- `index.html` (home), `code.html`, `validation.html`, `science.html`, `gallery.html`, `data.html`, `access.html`,
  `team.html`, `cite.html`
- `css/site.css`: all styling; colors are set once in `:root`.
- `images/banner.jpg`: FlexRT slices in four quantities (from `../make_banner_visualizations_v1.py`).
- `videos/`: for web-encoded movies (H.264, faststart, at most ~10 MB each; see `../web_movies/`).

## Editing
- The top bar is the same on every page: if you add, rename or remove a page, edit the `<ul class="nav">` in every
  file (and the "Explore" cards on the home page).
- To fill a section, replace its `<p class="placeholder">...</p>` with real content. Remove the
  `construction-note` line from a page once it is finished.
- Preview locally by opening `index.html` in a browser.

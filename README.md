# schicker.org

Personal academic website of Maximilian Schicker, PhD researcher at Zuse Institute Berlin.

Static site, no build step: `index.html`, `styles/main.css`, and `images/`. Deployed via GitHub Pages
(see `CNAME`).

## Editing

- Content lives entirely in `index.html`; each section is marked with an HTML comment.
- Colors and fonts are defined as CSS custom properties at the top of `styles/main.css`.
  Light and dark themes share the same layout and differ only in those tokens.
- `404.html` is served by GitHub Pages for unknown paths.
- No third-party requests: fonts are self-hosted in `fonts/` (declared at the top of `main.css`), and
  icons are an inline SVG sprite (Font Awesome Free, CC BY 4.0) at the top of `<body>` in `index.html`.
  To add an icon, copy its `<path>` from the Font Awesome Free SVGs into a new `<symbol id="i-name">`
  and use it as `<svg class="icon" aria-hidden="true"><use href="#i-name" /></svg>`.
- Bump `<lastmod>` in `sitemap.xml` when the content changes.

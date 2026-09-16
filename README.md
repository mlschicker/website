# schicker.org

Personal academic website of Maximilian Schicker, PhD researcher at Zuse Institute Berlin.

Static site, no build step: `index.html`, `styles/main.css`, and `images/`. Deployed via GitHub Pages
(see `CNAME`).

## Editing

- Content lives entirely in `index.html`; each section is marked with an HTML comment.
- Colors and fonts are defined as CSS custom properties at the top of `styles/main.css`.
  Light and dark themes share the same layout and differ only in those tokens.
- `404.html` is served by GitHub Pages for unknown paths.

# Portfolio

Single-page portfolio site, served by GitHub Pages at **https://lexfr377.github.io/portfolio/**.

Everything lives in `index.html`: no build step, no dependencies beyond Google Fonts.

## Features

- Career timeline with every role on one shared time axis; the current role's bar grows with today's date
- Project search (`/` to focus; `a | b` matches either term) plus focus-area filters with live counts
- Select a skill or a card tag to see every project that uses it
- Shareable state: `?q=rag`, `?tag=inference`, and `#p2-2` deep links that open a specific project
- Keyboard-operable project cards, skip link, visible focus, scroll-spy navigation
- Light / dark / auto theme, applied before first paint
- Print / save as PDF produces a fully expanded, light-themed resume

## Editing

Each project is a `.pcard` block inside its company section. Its `data-tags` attribute
(comma-separated) drives the filter buttons; keep the counts in the toolbar in sync when adding one.

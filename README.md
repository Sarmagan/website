# Personal Website — Suleyman Armagan Er

A minimal, dependency-free personal academic site: a single HTML file with all CSS and JS embedded, plus a headshot and a header painting.

## Features

- **Single-file site** — `index.html` contains all markup, styles, and scripts. No build tooling, no frameworks, no external JS.
- **Three-state theme** — System / Light / Dark. Defaults to system preference, remembers user choice in `localStorage`, and reacts live when the OS theme changes.
- **Smooth theme transitions** — a 300 ms cross-fade on background, color, border, and shadow when the theme changes (respects `prefers-reduced-motion`).
- **Seurat banner** — full-width painterly header with a subtle themed divider.
- **Digital-twin callout card** — gradient-bordered link to the Hugging Face Space.
- **Copy-email button** — one-click copy with a toast confirmation; falls back to `document.execCommand` on older browsers.
- **Mobile-first responsive** — works cleanly from 320 px up; respects iPhone safe areas (`env(safe-area-inset-*)`), boosts touch target sizes on small screens, and hides pipe separators in favor of flex gaps so links wrap gracefully.
- **Accessible** — semantic landmarks, `aria-label`s on icon-only controls, new-tab hints on external links, `rel="noopener noreferrer"`, live toast region, decorative images marked with empty `alt`, and a reduced-motion fallback.
- **Inline SVG favicon** — an "AE" monogram embedded via a `data:` URI (no extra network request).

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The entire site — HTML, CSS, and JS in one file. |
| `photo.jpg` | Headshot used in the hero section (circular crop applied via CSS). |
| `met_georges_seurat_1884.jpg` | Banner painting: *Study for A Sunday on La Grande Jatte* (Seurat, 1884). |

## Running locally

Just open the HTML file in a browser:

```bash
open index.html
```

No server is required. If you want a local server for correct `mailto:` and relative-URL behavior:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying

Because the site is pure static HTML + two images, it works on any static host. Easy options:

- **GitHub Pages** — push to a repo, enable Pages on the main branch.
- **Netlify / Vercel / Cloudflare Pages** — drag-and-drop the folder.
- **Any web host** — upload `index.html`, `photo.jpg`, and `met_georges_seurat_1884.jpg` to the web root.

No build step.

## Customizing

Most edits happen directly in `index.html`. Quick map:

- **Bio, links, blog entries** — inside `<div class="container">` near the bottom of the file. Update text, URLs, and sections as needed.
- **Color tokens** — CSS variables in `:root` (dark) and `[data-theme="light"]` at the top of the `<style>` block. Change accent, background, borders, etc. in one place.
- **Banner** — swap `met_georges_seurat_1884.jpg` for another image and update the `src` / `aria-label` / caption in the `.banner` block. Tune `object-position` or the `height: clamp(...)` value in the `.banner` CSS to taste.
- **Headshot** — replace `photo.jpg` (square aspect works best; CSS crops to a circle).
- **Favicon** — edit the inline SVG in the `<link rel="icon">` tag (currently an "AE" monogram on a blue-to-purple gradient).

## Browser support

Tested on recent Chrome, Safari, and Firefox (desktop + iOS / Android). The three-state theme toggle degrades to "system" on browsers that don't support `matchMedia('(prefers-color-scheme: dark)')`; the copy button falls back to `document.execCommand('copy')` if the Clipboard API is unavailable.

## Credits

- Banner image: Georges Seurat, *Study for A Sunday on La Grande Jatte*, 1884 — public domain via The Metropolitan Museum of Art.

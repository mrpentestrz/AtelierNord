# Atelier Nord — Demo site

A single-file portfolio showcase. Six movements, no build step, no setup.

## How to run it

Open `workshop.html` in a browser. That's it.

Works from `file://` (just double-click it), works from any static host (Netlify, Vercel, GitHub Pages, S3, an old USB drive), works offline. Single HTML file, ~50kb, zero dependencies beyond the two Google Fonts it loads.

## What's in it

1. **Particle identity** — 4,000 particles repulsing your cursor, settling into the studio name on idle
2. **Manifesto** — variable-font typography that responds to scroll velocity and cursor proximity
3. **Constellation** — case study cards with painterly placement and proximity magnification
4. **Live metrics** — animated dashboard with sparklines and pulse indicators
5. **Composer** — type a request, get a polished editorial UI component back instantly
6. **The door** — contact section with a sentiment-reactive input and a collapse-to-light send animation

## Easter egg

Press `~` (tilde / backtick) anywhere on the page to drop the developer console showing live state. Press it again or `Esc` to close. Nice for technical clients.

## Customizing

- **Studio name:** Search/replace `Atelier Nord` throughout the file
- **Project cards:** Edit the `projects` array near the top of the constellation movement
- **Manifesto copy:** Edit the `<div class="manifesto-text">` block in the HTML
- **Colors:** Theme variables are in the `:root` CSS block at the top
- **Composer library:** The `CURATED` object holds the component templates — add your own keyed by category, and add a regex match in `pickCurated()`

## Files

- `workshop.html` — the site
- `README.md` — this file

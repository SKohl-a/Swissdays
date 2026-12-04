# Midway Swiss Days website

Static rebuild of midwayswissdays.org (previously on Webflow). Plain HTML/CSS/JS, no build step.

- `index.html` – home
- `2026-event.html`, `entertainment.html`, `vendor.html`, `parade.html`, `10k-run.html`, `swiss-miss.html`, `honored-citizen.html`
- `css/styles.css` – all styling (brand red `#da291c`, cream `#f0ede7`, Vollkorn + Fira Sans)
- `js/main.js` – mobile menu
- `images/` – optimized copies of the original site's images

Preview locally: `python3 -m http.server` then open http://localhost:8000.
Deploys as-is to GitHub Pages, Netlify, Vercel or any static host.

Header and footer are repeated in each page; when you change the menu, update all 8 files.

## Redesign (`redesign/`)

A designer's take on the same content, for comparison: open `redesign/index.html`.
It shares `images/` with the faithful rebuild and has its own `redesign/css` and `redesign/js`.

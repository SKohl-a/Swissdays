# Midway Swiss Days website

Redesigned static version of midwayswissdays.org (previously on Webflow). Plain HTML/CSS/JS, no build step.

- `index.html` – home
- `2026-event.html`, `entertainment.html`, `vendor.html`, `parade.html`, `10k-run.html`, `swiss-miss.html`, `honored-citizen.html`
- `css/styles.css` – all styling (Swiss red `#d52b1e`, alpine green `#24453b`, paper `#fbf8f3`, Vollkorn + Fira Sans)
- `js/main.js` – mobile menu and the Friday/Saturday schedule tabs
- `images/` – optimized copies of the original site's images

Preview locally: `python3 -m http.server` then open http://localhost:8000.
Deploys as-is to GitHub Pages, Netlify, Vercel or any static host.

Header, footer and the announcement bar are repeated in each page; when you change them, update all 8 files.

# YouTube Clone (HTML/CSS)

A simple **YouTube homepage UI clone** built with **pure HTML + CSS** (no frameworks).  
This project focuses on layout skills: Flexbox, CSS Grid, fixed header/sidebar, and responsive breakpoints.

## Demo

- **Deploy on Netlify**: this repo is already configured (see **Deployment** below).

## Project structure

- **`site/`**: the deployable website (this is what Netlify publishes)
  - **`site/index.html`**: main page
  - **`site/styles/`**: CSS split by UI area (general/header/sidebar/videos)
  - **`site/icons/`**: SVG icons
  - **`site/images/`**: images + thumbnails
- **`practice/`**: extra HTML/CSS exercises (not deployed)

## Run locally

You can open it directly:

- Open `site/index.html` in your browser

Or run a simple local server (recommended so paths behave like a real site):

```bash
# Python (if installed)
python -m http.server 5173 --directory site
```

Then open `http://localhost:5173`.

## Deployment (Netlify)

This repo includes `netlify.toml` with:

- **Publish directory**: `site`
- **Build command**: none (static site)

### Deploy from GitHub (recommended)

1. Push this repo to GitHub.
2. In Netlify: **Add new site → Import from Git**
3. Select your GitHub repo.
4. Netlify will auto-detect `netlify.toml`.
5. Deploy.

## What I built / learned

- Header layout with tooltips and fixed positioning
- Sidebar navigation
- Responsive video grid using media queries
- Hover effects + simple “channel card” tooltip

## License

MIT — see `LICENSE`.

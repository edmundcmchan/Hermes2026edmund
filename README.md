# Hermes2026edmund

## Todo List Web App 📝

A single-file, modern todo list app (`index.html`) — no build tools, no dependencies.

**Features:**
- Add / edit / delete / complete todos (inline editing, animated checkboxes)
- Filters: all / active / completed, plus "clear completed"
- 5 color themes: Light, Dark, Ocean, Forest, Sunset (switchable, remembered)
- Progress bar + stats
- Data persisted in the browser via `localStorage`

**Live site (GitHub Pages):** https://edmundcmchan.github.io/Hermes2026edmund/

## CI / CD

`.github/workflows/deploy-pages.yml` — on every push to `main`, GitHub Actions
uploads the site artifact and deploys it to GitHub Pages automatically.

## Develop locally

No setup needed: open `index.html` in a browser.

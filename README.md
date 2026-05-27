# Tara — Landing Page

iMocha's conversational AI interviewer. Single-file static landing page.

## Local preview

```bash
cd tara-landing
python3 -m http.server 3000
# open http://localhost:3000/
```

## Deploy

This repo deploys to **Render** as a static site. The `render.yaml` Blueprint
auto-configures the service — no build step, publishes from the repo root,
rewrites all unknown routes to `index.html`.

Push to `main` to ship.

# Chalkline

Training log for boulderers: daily readiness check-ins, ramp rate (acute:chronic workload), trip planning, limiter work, technique, warm-ups and a session guide.

This folder is an installable web app (PWA). It has no build step and no server code.

## Run locally

```
python3 -m http.server 8080
```

Open http://localhost:8080.

## Install

- **iPhone / iPad:** open the site in Safari, tap Share, then Add to Home Screen.
- **Mac:** Safari > File > Add to Dock, or Chrome/Edge > Install Chalkline from the address bar.
- **Windows:** Edge or Chrome > Install Chalkline from the address bar.

## Data

Everything is stored on the device (localStorage). Use How it works > Download backup to move a log between devices. Cross-device sync needs a backend and is not built yet.

## Hosting

Any static host works (GitHub Pages, Netlify, Cloudflare Pages). HTTPS is required for install and offline use.

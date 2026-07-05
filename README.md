# Sadga Dashboard

A mobile-first, installable dashboard. It's a single static page — no build
step, no dependencies — with a responsive layout, automatic light/dark theme,
touch-friendly charts, and PWA support so it can be added to a phone's home
screen and opened like a native app (it even works offline once visited).

<p>
  <img src="docs/screenshot-phone.png" alt="Phone view" width="240">
  <img src="docs/screenshot-desktop.png" alt="Desktop view" width="520">
</p>

## Use it from your phone

The dashboard needs to be served over HTTPS (or localhost) for the
service worker and "Add to Home Screen" to work. Two easy options:

### Option A — GitHub Pages (recommended)

A deploy workflow is included (`.github/workflows/pages.yml`). One-time setup:

1. Merge this branch to `main`.
2. In the repo: **Settings → Pages → Source → GitHub Actions**.
3. Push to `main` (or run the workflow manually from the Actions tab).

The dashboard will be live at `https://<your-username>.github.io/sadga/`.
Open that URL on your phone, then use **Add to Home Screen** (Share menu on
iOS, browser menu on Android) to install it.

> Note: on a free GitHub plan, Pages sites for **private** repos aren't
> available — either make the repo public or use Option B.

### Option B — run locally on your network

```sh
npx http-server -p 8080
```

Then open `http://<your-computer's-LAN-IP>:8080` from a phone on the same
Wi-Fi. (Service-worker/PWA features need HTTPS, so plain viewing works but
installation may not — Pages is the better long-term home.)

## Wiring up real data

All sample data lives in one clearly marked block at the top of the script in
`index.html` (look for `DATA`). Replace it with a `fetch()` of your real
source; the app only needs an array of days, oldest → newest:

```js
{ date: Date, newUsers: n, returningUsers: n, revenue: n, orders: n,
  channels: { "Web": n, "iOS app": n, ... } }
```

Everything else — stat tiles, deltas vs the previous period, sparklines,
charts, tables, and the 7/30/90-day range filter — derives from that array.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: layout, styles, charts, sample data |
| `manifest.webmanifest` | PWA manifest (name, icons, standalone display) |
| `sw.js` | Service worker: offline app-shell cache (bump `CACHE_VERSION` on changes) |
| `icons/` | App icons (SVG source + rendered PNGs) |
| `.github/workflows/pages.yml` | Deploys the site to GitHub Pages on push to `main` |

## Accessibility notes

- Light and dark palettes are colorblind-validated; series identity is never
  color-alone (legend + direct labels).
- Every chart has a "View data as table" fallback.
- Tooltips work with touch (tap/drag on the charts) as well as hover.

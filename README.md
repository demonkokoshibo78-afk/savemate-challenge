# SaveMate Challenge

Offline-ready Progressive Web App (PWA) for savings challenges, expense tracking, goal planning, and daily physical streaks — with **Add to Home Screen** support on Android and iOS.

## Live Preview & Hosting

- **GitHub Pages:** `https://demonkokoshibo78-afk.github.io/savemate-challenge/`
- **Vercel:** Import this repository on [vercel.com](https://vercel.com), leave Framework Preset as **Other**, and click **Deploy**.

## Add to Home Screen

- **Android (Chrome / Edge):** Open the live HTTPS URL and tap the **Install** banner, **Settings → Add to Home Screen**, or browser menu (**⋮**) → **Install app / Add to Home screen**.
- **iPhone / iPad (Safari):** Open the live HTTPS URL → tap **Share** → **Add to Home Screen** → **Add**.

## Files

- `index.html` — SaveMate Challenge app with PWA metadata, install banner, Settings install button, dynamic `theme-color`, and Service Worker registration.
- `manifest.json` — Web App Manifest (`standalone` display, theme colors, app icons).
- `sw.js` — Offline-first Service Worker (network-first for navigation, cache-first for static assets).
- `icons/` — App icons (`192x192`, `512x512`, maskable `512x512`, `apple-touch-icon`).
- `vercel.json` — Clean headers for `sw.js` and `manifest.json` on Vercel.

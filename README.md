# WealthVault PWA Package

Contents:
- `index.html`: Your WealthVault app wired with PWA manifest, Apple touch icon, favicon, and service worker registration.
- `manifest.webmanifest`: Standalone PWA manifest referencing your custom icon set.
- `sw.js`: Cache-first offline service worker with fallback to `index.html`.
- `apple-touch-icon.png` & `favicon.png`: iOS and browser icons generated from your uploaded image.
- `icons/`: App icons in 72, 96, 128, 144, 152, 192, 384, and 512px plus a maskable 512px icon.

## Hosting & Installation
Service workers require HTTP(S) (not `file://`).
1. Upload all files in this folder to GitHub Pages (or any static host).
2. Open the hosted URL in Chrome on Android or Safari on iOS.
3. Tap **Install app** / **Add to Home Screen**.

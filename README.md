# Stuffy Catch

A catching game: stuffies of different sizes fall from the sky yelling for help. Slide your paper bag left and right to catch them, earn money, and buy a bigger bag to catch bigger stuffies. Watch out for scissors.

**Play:** https://decablitz.com/game-stuffy-catch/

## Install on your phone or iPad

- **iPhone / iPad (Safari):** open the link → Share → **Add to Home Screen**
- **Android (Chrome):** open the link → ⋮ → **Install app** (or **Add to Home screen**)

It opens full screen and works offline after the first visit. Money, bag size and the chosen background save on the device.

## How it plays

- Drag left and right (or use the arrow keys / A and D) to move the bag.
- Each catch earns money: $1, $3, $8, $20 or $50 depending on the stuffy's size.
- **Bigger bag** costs $10, $40, $120, then $350. Each size lets you catch the next size of stuffy; ones that are too big bounce off.
- **Scissors:** catching them cuts the bag down one size. Any stuffy they touch breaks into parts.
- **Background:** Natural, Rainbow, Space or Sunset.
- Sound effects are synthesized in the browser (no recordings).

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole game (HTML, CSS, JS in one file) |
| `vendor/three.min.js` | three.js r128 (MIT), bundled so the game works offline |
| `manifest.webmanifest` | App name, icons, full-screen settings |
| `sw.js` | Service worker that caches the game for offline play |
| `icons/` | Home-screen and app icons |

When you change the game, bump `CACHE` in `sw.js` (e.g. `stuffy-catch-v2`) so installed copies pick up the update.

## Hosting

Served by GitHub Pages from the `main` branch root (Settings → Pages → Deploy from a branch → `main` / `/ (root)`).

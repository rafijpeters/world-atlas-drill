# Atlas Drill

Learn the 193 UN member countries by region. Study labelled maps, quiz yourself with labels removed (Find it, Name it, multiple-choice Quiz), play the Flags game, and review the countries and flags you keep missing in the Audit.

Works offline once opened. Progress is saved on your device only; use Audit > Backup to export, copy or import it.

## Deploy on GitHub Pages (free)

1. Create a public repository and upload everything in this folder to its root (keep the folders).
2. Repository Settings > Pages > Build and deployment > Source: "Deploy from a branch", Branch: `main`, folder `/ (root)`. Save.
3. After a minute the site is at `https://<your-username>.github.io/<repo-name>/`.

## Install on a phone

- iPhone (Safari): open the site, tap Share, then "Add to Home Screen".
- Android (Chrome): open the site, tap the menu, then "Install app" or "Add to Home screen".

## Updating

Edit the files, then change `VERSION` in `sw.js` (for example to `atlas-drill-v2`) so phones fetch the new version.

## Credits

Map data: Natural Earth via the `world-atlas` package (public domain). Flags: `flag-icons` by Panayiotis Lipiridis (MIT, see `LICENSE-flag-icons.txt`). Libraries: d3 (ISC), topojson-client (ISC). Fonts: Barlow Condensed and Inter (SIL Open Font License, see `fonts/`).

USDT Khata — Android PWA package

Files:
- index.html: the ledger app
- manifest.webmanifest: install name, icon and standalone display settings
- sw.js: caches the app shell for offline opening
- icon-192.png and icon-512.png: home-screen icons

Mobile deployment:
1. Upload all five files to the SAME folder in a GitHub repository.
2. Enable GitHub Pages for that repository (Deploy from a branch, main, /root).
3. Open the published HTTPS Pages URL in Chrome while online.
4. Wait for the page to load fully once; this installs the offline cache.
5. Use Chrome menu > Install app (or Add to Home screen).
6. Open the installed app once, then test with Airplane mode.

Important:
- Keep all files together; do not upload only index.html.
- The app's records are stored in browser/device storage under localStorage key "usdtKhata".
- Acode Preview and the installed Chrome app may use different storage areas.
- Export a JSON backup before switching from Acode Preview if you want to keep any entries.
- This app does not connect to wallets or upload transaction records.
- Keep exported backups private. Never enter wallet seed phrases or private keys.

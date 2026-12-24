# JMM Karigar Ledger — installable app

Install page for the JMM Karigar Ledger. It shows the Google Apps Script ledger full screen,
with the JMM logo as the app icon, so phones and laptops can install it like an app.

- `index.html` — the app page. `APP_URL` holds the Google web app link (ends in `/exec`).
- `manifest.webmanifest`, `icons/` — name, colours and icons used when installing.
- `sw.js` — keeps the page and icons cached so the app opens quickly. Ledger data is never stored here.

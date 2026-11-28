# Eternal Abundance Journal — PWA package

## Package contents
- `index.html` — the uploaded journal HTML, preserved as supplied
- `manifest.json` — installable app metadata and icon declarations
- `service-worker.js` — app-shell caching for offline launch
- `icons/` — 192px and 512px app icons using the approved matte champagne-gold tile with black crown and infinity emblem

## Important
This package is prepared for HTTPS static hosting. It is not deployed yet.
The service worker caches only the app shell and same-origin icon/manifest assets. It does not cache Supabase authentication or database traffic.

## Before installing
1. Upload the contents of this folder to the root of an HTTPS static website.
2. In Supabase Authentication URL Configuration, set the hosted website as the Site URL and add the hosted URL to Redirect URLs.
3. Open the hosted website in Chrome, sign in, and verify cloud sync.
4. In Chrome, use the browser menu and choose Install app or Add to Home screen (the exact wording can vary).

## Data and limitations
- Journal records and display preferences are synced through the existing Supabase integration.
- Screenshots are not currently saved or cloud-synced by this HTML version.
- Cross-device sync still needs a real second-device test.
- Offline caching provides the app shell only; Supabase sign-in and cloud sync require an internet connection.

ETERNAL ABUNDANCE JOURNAL — VERSION 2.0
OBSIDIAN CHAMPAGNE GOLD EDITION

WHAT'S NEW
- Complete redesigned responsive trading dashboard with charcoal/graphite surfaces and restrained champagne-gold accents.
- Left navigation rail on desktop and compact icon navigation on smaller screens.
- KPI cards for Total P&L, Win Rate, Profit Factor, and Total Trades.
- Trading calendar, overall equity curve with 1M/3M/6M/1Y/All ranges, and right-side Account Overview.
- Performance by Day, Account Performance allocation, Recent Trades, and Accounts by Category.
- Appearance Studio includes independent Transparency and Matte Finish sliders, editable HEX colors, and alternate presets.
- Dashboard section visibility and move controls, saved layout profiles, journal identity customization, and month/year calendar navigation.
- Appearance and workspace preferences remain in the existing Supabase JSONB journal payload and sync across devices.

EXISTING FEATURES RETAINED
- Supabase authentication and cloud sync.
- Accounts, account categories, archive/restore, trade entry/editing, trade details, custom date/time picker, account analytics, privacy/display preferences, and monthly calendar P&L.
- Existing localStorage keys and Supabase table structure remain compatible.
- Existing app icons are retained.
- Trade screenshots now save to local IndexedDB, upload to the private Supabase Storage bucket `eaj-trade-screenshots` when signed in and online, and appear in Trade Details through temporary signed links. Screenshot paths are stored in the trade record; image binaries are not stored in the JSONB journal row.

INSTALL / DEPLOY
1. Keep index.html, manifest.json, service-worker.js, README.txt, and the icons folder together in the website root.
2. Upload/replace these files in the existing GitHub repository and allow GitHub Pages to redeploy.
3. Open the site on your phone and laptop. Sign in with the same Supabase account. Existing cloud data should load as before.
4. If an installed PWA displays the previous version, close it completely and reopen after the service worker refreshes.

IMPORTANT
- The sample values in the design concept are not real data. Dashboard totals and charts are calculated from the accounts and trades stored in your journal.
- Supabase sign-in, cloud synchronization, and screenshot uploads require an internet connection. Screenshot selections are retained locally while offline and can upload when the same device reconnects.
- Screenshot upload expects the private `eaj-trade-screenshots` bucket and an authenticated Storage policy that allows each user to write/read objects inside a folder named with their own auth user ID. If that policy is not already in place, the app will report an upload error and keep the local screenshot copy; do not make the bucket public.
- Never publish a Supabase service-role/secret key in browser code. The existing browser-safe configuration is retained.

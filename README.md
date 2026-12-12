# Beizat

Personal finance app: income, expenses, debts and a 36-month cash forecast in KWD. Part of meshari.app.

- Live: https://beizat.meshari.app
- Files: `index.html` (the app) and `meshari-auth.js` (shared sign-in for all meshari.app apps). Keep them in the same folder.
- Icons: `apple-touch-icon.png` (iPhone Home Screen), `icon-192.png` / `icon-512.png` + `manifest.webmanifest` (Android, installed app), `icon.svg` (browser tab).
- Data lives only in Supabase (project "Meshari Applications", table `beizat_records`), protected by row level security: only the owner's account, on a signed-in device, can read or write it. The publishable key in the code is meant to be public.
- A new device asks for email and password once; after that it opens without a password. Devices and sign-out are in More → Setup → Storage.

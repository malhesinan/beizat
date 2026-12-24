# Beizat

Personal finance app: income, expenses, debts and a 36-month cash forecast in KWD. Part of meshari.app.

- Live: https://beizat.meshari.app
- Files: `index.html` (the app), `meshari-auth.js` (shared sign-in for all meshari.app apps, v1.2.2, unchanged copy) and the `vendor` folder: `supabase-js-2.120.0.js` (the Supabase library that the sign-in file loads), `jspdf-2.5.1.umd.min.js` and `jspdf-autotable-3.8.2.min.js` (PDF export), `exceljs-4.4.0.min.js` (Excel export), `xlsx-0.18.5.full.min.js` (reading an Excel file in Past years → import). Keep them together: the `vendor` folder sits beside `index.html` and `meshari-auth.js`.
- No code comes from an outside server (2.10.2, 25 Dec 2026): these five libraries used to be loaded from jsDelivr and cdnjs and are now this app's own files, the same versions, byte for byte the files of their npm packages. Where each came from and how it was checked: `vendor/README.md`. Only the fonts still come from Google Fonts.
- Icons: `apple-touch-icon.png` (iPhone Home Screen), `icon-192.png` / `icon-512.png` + `manifest.webmanifest` (Android, installed app), `icon.svg` (browser tab).
- Data lives only in Supabase (project "Meshari Applications", table `beizat_records`), protected by row level security: only the owner's account, on a signed-in device, can read or write it. The publishable key in the code is meant to be public.
- A new device asks for email and password once; after that it opens without a password. Devices and sign-out are in More → Setup → Storage.

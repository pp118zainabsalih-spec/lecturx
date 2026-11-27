# ليكچر — Lecture

Study app for pharmacy students. Live at https://lecturx.com

- `public/` — the app (single `index.html`, service worker, manifest, icons). Everything here is served as-is.
- `firebase.json` — Firebase Hosting settings.
- `firestore.rules` — Firestore security rules (published from the Firebase console; keep this copy in sync).
- `.github/workflows/deploy.yml` — every push to `main` publishes `public/` to Firebase Hosting, keyless (Workload Identity Federation).
- `.github/workflows/preview.yml` — every push to the `preview` branch publishes `public/` to an unlisted preview link (Firebase Hosting preview channel). The live site is not touched.

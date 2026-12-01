# Learn Thai

Ant's own Thai learning app — daily plan, phrase flashcards (spaced repetition), tone trainer and Thai script lessons. Installed on the iPhone home screen and synced through Supabase (project `ant-data`).

- `index.html` – the whole app
- `config.js` – Supabase URL and publishable key (public by design)
- `icon-*.png` – home screen icon

Progress is stored in the table `thai_progress` (closed to the web). The app can only call `thai_get` and `thai_put`, which need the private key from Ant's link; unknown keys are refused.

Private link: `https://kitesurfingant-ops.github.io/learn-thai/#ant.<key>` (the key is not stored in this repo).

Speech uses the device's own Thai voice (iPhone: Settings › Accessibility › Spoken Content › Voices › Thai).

## Updating
Bump `APP_VERSION` in `index.html` with every change. When the app opens it fetches the live page fresh and reloads onto a newer version, so the home-screen copy never gets stuck.

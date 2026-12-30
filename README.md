# My Day

A mobile-first personal operating system combining **Productivity**, **Discipline**, **Development**, **Reflection**, **Sleep**, and **Gym** tracking in a single zero-dependency web app.

## Files Included
- `index.html` — Complete self-contained application (HTML, CSS, JS).
- `manifest.json` — Web app manifest for iPhone "Add to Home Screen" standalone mode.
- `.nojekyll` — Ensures GitHub Pages serves all files cleanly.

## Key Features
- **Five Pillars:** Home (3-ring SVG overview), Productivity (Tasks & Calendar), Discipline (Habits & 26-week heatmap), Development (Goals & Projects), Reflection (Journal, Reviews & Ideas), Performance (Analytics, Sleep & Gym).
- **Reusable Gym Plans:** Build workout templates once, assign them to your Mon–Sun Weekly Split, and launch one-tap **Live Workout Mode** pre-filled with your previous weights and reps (plus rest timer). You can also click **Save Plan** on any logged workout to turn it into a template.
- **Sleep Score:** Transparent 0–100 score across duration, bedtime consistency, wake-up consistency, and subjective rest quality. Handles cross-midnight sessions and provisional scoring automatically.
- **No Nutrition Module:** Streamlined around the core pillars.
- **Local Persistence:** Safely preserves and uses your existing `localStorage` data under the `myos` key, with JSON export/import in Settings.

## Deploy to GitHub Pages
1. Extract this ZIP directly into your GitHub repository root (replacing your old `index.html` or `my-day.html`).
2. Commit and push to your default branch (`main`).
3. In GitHub **Settings → Pages**, set the source to deploy from the `main` branch (`/root`).

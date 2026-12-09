# NEXUS — Productivity OS

An offline-first personal productivity workspace built as a lightweight Progressive Web App (PWA).

## Features

- Task manager with priorities, due dates, filters, editing, and completion tracking.
- Pomodoro timer with focus, short-break, and long-break modes.
- Quick notes with automatic saving.
- Dashboard statistics and task-priority overview.
- Dark and light themes.
- Local browser storage; no account or cloud database required.
- Automatic rotating recovery snapshots (up to five).
- JSON backup export and import.
- Calendar export (`.ics`) for tasks with due dates.
- Installable PWA with service-worker caching for offline use.

## Run locally

For basic use, open `index.html` in a modern browser. For PWA installation and service-worker offline caching, serve the files from **HTTPS** or **localhost**.

## Deploy with GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Wait for the Pages deployment to finish and open the published URL.

## Data and backups

NEXUS stores tasks, notes, theme preferences, and recovery snapshots in the browser's local storage on the current device and site origin. Data is not automatically synced between devices.

- Use **Backup** regularly to export a JSON copy.
- Use **Import** to restore a previously exported JSON backup.
- Use **Restore snapshot** to recover one of the latest local snapshots.
- Clearing browser/site data can permanently remove locally stored data. Recovery snapshots are not a substitute for an external backup.

## Project files

- `index.html` — application interface and logic.
- `manifest.webmanifest` — PWA metadata.
- `sw.js` — offline cache service worker.
- `icon.svg` — application icon.

## Browser support

Use a recent version of Chrome, Edge, Firefox, or Safari. PWA installation behavior varies by browser and operating system.

## License

No license has been specified yet. All rights remain with the project owner.

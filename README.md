# Weight Log PWA

A static, offline-capable personal weight tracker. Entries are stored in IndexedDB on the device. The app has no login, analytics, remote database, or automatic upload.

## Run and publish

The included GitHub Actions workflow deploys the static app to GitHub Pages. Push the app files and `.github/workflows/pages.yml` to the `main` branch of a GitHub repository, then set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**. The workflow stages only `index.html`, `manifest.json`, the service worker, and the three icons, so the local import file is not published. Open the resulting HTTPS URL in Chrome on Android. The service worker requires HTTPS (localhost is suitable for development).

`weight-log-import.json` is a user data file for preview/import and is deliberately excluded by `.gitignore`. Keep it local; do not add it to a public repository.

## Data and backups

The app stores one `{ date, weight }` record per local calendar date. JSON backups use schema version `1`:

```json
{
  "schemaVersion": 1,
  "createdAt": "2026-12-03T00:00:00.000Z",
  "entries": [{ "date": "2026-12-03", "weight": 72.4 }]
}
```

Restore validates the full file and merges by date in one IndexedDB write transaction; backup values win on date conflicts. The app records the last successfully exported time, but cannot verify that a shared/downloaded file was saved to Drive. Export backups regularly. Clearing browser site data, uninstalling, or device loss can still remove the local log.

## Pixel verification

Follow [PIXEL-TEST-PLAN.md](PIXEL-TEST-PLAN.md) on the Pixel 7 using Chrome. Chrome's current Android install menu can say **Install** or **Install and create shortcut**. Device installation, offline use, Android share/file-picker flows, and the acceptance scenarios need hands-on verification on that device before calling the release complete.

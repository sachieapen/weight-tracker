# Pixel 7 acceptance test plan

Run these checks on the Pixel 7 in Chrome after the app is published over HTTPS. Leave the supplied history file on the development machine; it is ignored by Git and the Pages workflow only publishes the six app assets.

## Install and first run

- [ ] Open the GitHub Pages HTTPS URL in Chrome on the Pixel 7.
- [ ] Open Chrome's **More (⋮)** menu and choose **Install** or **Install and create shortcut**, then **Install**.
- [ ] Launch from the new home-screen icon. Confirm standalone display and no sign-in screen.
- [ ] Confirm the status accurately says whether persistent browser storage was granted.

## Import supplied history and inspect the app

- [ ] Transfer `weight-log-import.json` to the Pixel 7 (USB, Drive, or another user-chosen method), then use **Import history**.
- [ ] Confirm the import message reports **149 imported, 0 updated, 0 skipped** on an empty log.
- [ ] Confirm newest-first history begins with 3-Dec-2026 at 74.2 kg and ends with 30-May-2026 at 78.1 kg.
- [ ] Confirm intentionally blank periods remain absent: 20–26 Jul, 1–19 Sep, 26 Sep–5 Oct, 12 Nov, and 22–23 Nov.
- [ ] Confirm 1-week, 30-day, 90-day, 6-month, 1-year, and all-time ranges; 1 week is selected by default. Use +/−, pinch to zoom, drag to pan, and Reset.
- [ ] Tap a daily-weight dot and confirm the selected date and logged weight appear; the selected dot should be highlighted.
- [ ] Confirm History is condensed into collapsed month sections, newest month first, with an entry count on each heading. Expand a month and verify dates remain newest first and Edit/Delete still work.
- [ ] Check the rolling average manually: for 30-May through 5-Jun the seven values average 77.8857 kg, displayed about 77.9 kg.
- [ ] Check a gap window: on 27-Jul, only the 27-Jul measurement is in its trailing seven calendar days, so the average is 75.1 kg.
- [ ] Check weeks 1–7 Jun: average is about 77.3 kg across 7/7 days, compared with 78.1 kg across 2/7 days for 25–31 May; change is about −0.8 kg.
- [ ] Check the empty weeks around the gaps show N/A for comparison, not zero or a comparison to a non-adjacent week.

## Daily logging and persistence

- [ ] Save a weight for today, then reopen the app and confirm it remains.
- [ ] Save a past date; save another value for that same date and confirm it overwrites the value.
- [ ] Try blank, zero, negative, non-numeric, and more-than-one-decimal values; confirm each is rejected with feedback.
- [ ] Edit a history value; delete another and confirm the delete prompt appears.
- [ ] Turn on airplane mode; confirm logging, history, chart, and weekly comparison still work.
- [ ] Turn airplane mode off. Confirm Chrome site data has not been cleared.

## Backup and restore

- [ ] Tap **Back up now**. Confirm Android's share sheet offers destinations such as Google Drive; selecting Drive should not require downloading the file first.
- [ ] Save to Drive and confirm the generated filename is `weight-log-2026-12-03.json` (or the phone's current local date), with schema version, timestamp, and all entries.
- [ ] Confirm the app labels the timestamp **Last backup exported** and reports 149 entries. The app cannot confirm the Drive upload itself.
- [ ] Test a share failure/cancel and confirm the download fallback is offered/started.
- [ ] Restore a copy with one new date and one conflicting date; confirm the app previews the counts, backup values win after confirmation, and unrelated current entries remain.
- [ ] Restore a malformed JSON file and a file with an invalid record; confirm the existing log is unchanged and a clear error is shown.
- [ ] Confirm restoring does not change **Last backup exported**.

## Update check

- [ ] Publish a small app update that increments the service-worker cache version.
- [ ] Open the installed app online, wait for the new service worker to activate, close/reopen, then go offline and confirm the new shell works with the existing IndexedDB log intact.

Record failures and screenshots in this file as checks are completed. Do not mark the Pixel acceptance tests complete based only on desktop or emulator results.


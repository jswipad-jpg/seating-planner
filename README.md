# ClassView 3.7 — fictional-data test build

## Update
1. Before updating, export and verify a backup from ClassView 3.6. Do not delete the existing app or browser storage.
2. Extract the ZIP. Upload all six files to the root of your existing seating-planner GitHub Pages repository, replacing the originals. Keep the established URL, origin and path. Never upload pupil exports, backups or photos to GitHub.
3. Commit only when ready. Open the same app URL while online. If the previous interface persists, close and reopen the app online and reload; do not clear website data. Check Settings shows ClassView 3.7.
4. Test with fictional data on your physical iPad before considering real data.

## What's changed
- Adaptive sidebar and dashboard; separate classes, classrooms, insights and settings.
- Wide teaching canvas, compact bottom controls, more menu, focus mode, fit controls and native-inspired panels.
- History CSV export; privacy no longer shows pupil initials or unseated names.
- Existing classroom editor, pupil details, class wizard, seating engine, importers and local data format retained.
- Room selection from the dashboard assigns the room to the current class on confirmation.

## Storage and safeguards
No new external services, tracking, CDN, automatic cloud sync or network data transfer. IndexedDB name seating-vault, version 1, AES-GCM sealed record and backup format seating-plain-v35 retained. Existing passphrase-protected vaults remain locked until the passphrase is supplied. Device mode stores its nonextractable encryption key beside the ciphertext, so it is not independent protection against malicious app code or access to the unlocked browser. Standard backups are readable JSON; encrypted backups require a separate passphrase. Save manually to approved school OneDrive; the app cannot verify where it was saved. The service worker cache version is updated without changing the database.

## Verification and limits
JavaScript syntax checks and a fictional-data Node harness passed: dashboard navigation, selecting a pupil excluding absentees and prioritising fewer ticks, end lesson/history, swap/undo, seating generation, room add/undo/redo, snap state, CSV parsing, flags, privacy state, AES-GCM ciphertext round trip and passphrase-encrypted backup restoration. The harness used a mock DOM and persistence adapter; it does not validate actual Safari rendering, pointer gestures, offline service worker operation, file picker, real IndexedDB migration or device storage. The isolated browser could not reach the local test server, and file URLs were blocked; no visual inspection or live iPad test was possible. Do not rely on this as a security review or production readiness certification.

## iPad acceptance test
- Verify Home, Classes, Rooms, Insights and Settings; open each fictional class and return home.
- Check the seating plan fills the landscape viewport; test focus, fit all, fit width, zoom and scrolling.
- Try attendance, multiple ticks, picker, strategies, privacy mode, end lesson and CSV history.
- Try add/move/resize/rotate/duplicate/delete room furniture and desks, undo/redo, snap and row moves.
- Try class wizard, CSV/Word photo imports, bulk edits and photo upload. Use fictional pupils only.
- Verify the 3.6 backup restores, offline opening works after online loading, changes survive reopening, and both storage modes work as expected. Do not erase existing records to troubleshoot.
- School approval and independent security review are required before real pupil data. No learner data was used in development.

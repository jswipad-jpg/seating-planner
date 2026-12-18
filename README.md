# ClassView 3.8 — fictional-data test build

## Upgrade
Back up your current app first. Keep the same GitHub Pages URL and browser storage. Replace the six app files with this ZIP's files; do not upload the separate fictional import pack or any pupil records/backups. Reload online. Settings should show ClassView 3.8. Do not erase local website data to refresh an update.

## Changes
- Larger pupil photos and names; compact icon flags and participation counters only when nonzero.
- Teaching toolbar has direct attendance, select pupil, seating, end lesson, pupils, room, history and class-details controls. Pupils opens grouped management and import actions. Focus hides secondary actions.
- Class names, subjects, year groups and colours editable; classroom and furniture renaming. Class deletion requires explicit confirmation.
- Individual flag manager with icon choice and migration of existing pupil flags on rename. In-use flags cannot be removed.
- Seat size and position use individual numeric fields. Class setup uses clearer step indicators, labelled fields and grouped actions.
- New storage starts with zero pupils and classes; a generic 32-seat room template remains available. Existing records, including prior demo classes, are not automatically removed. Delete unwanted classes explicitly using Edit class.

## Storage and safeguards
Existing IndexedDB seating-vault v1, sealed record format and plain backup format seating-plain-v35 remain unchanged. Empty class lists are now accepted. Device mode retains its encryption key with local ciphertext, not independent protection against malicious app code. Encrypted backups use a separate passphrase; readable backups must be stored manually in approved school OneDrive. No automatic cloud sync, external services, CDN or tracking. The service worker cache version changes without changing the database. The lock and privacy safeguards remain. Do not use real pupil records prior to school approval and independent security review.

## Verification
Syntax and mocked-DOM/model tests passed for a new empty data set, dashboard routes, selection, absence, participation history, swaps and seating, room edits/undo/redo, snap, CSV parsing, flags, privacy state, AES-GCM and passphrase backup round trip. The separate test fixture was rendered and inspected; CSV, DOCX and filenames match. Actual iPad rendering, file picker, browser IndexedDB migration and import UI need testing on a physical iPad. Existing user data was not accessed or changed.

## iPad test
1. Back up before updating. Confirm Settings displays 3.8 and existing classes remain.
2. Create a fictional class; import the separate CSV and Word photo sheet. Confirm 28 pupils, images, flags and strategies.
3. Check names, photos, multiple icons, ticks and toolbar. Test focus and privacy.
4. Rename class, room, furniture and flag; verify the existing pupil flags update when renamed.
5. Test class wizard, classroom tools, random selection, attendance, lesson history, backup/restore and offline reopening.

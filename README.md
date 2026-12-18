# ClassView 3.9.3 — fictional-data test release

## Install
Before updating, export a backup from 3.8 and confirm you can locate it. Replace the six application files in your existing GitHub Pages repository, keeping the same URL and browser storage. Do not upload any pupil data, backup or photo sheet to GitHub. Reload online; Settings should show 3.9.3. Do not clear browser data to refresh.

Use the separate 3.8 fictional import pack for testing. A fresh install has no learner data; the standard blank classroom template has 32 seat positions.

## Rooms and seating
Rooms are independent of classes. Create a classroom before creating a class, choose a template and adjust dimensions and front. Default split-block template: 4 rows x 8 seats, two blocks of 4 with a central aisle, 32 total. Other template options: rows, pairs, groups, horseshoe, exam and blank. Room editor uses the actual geometry; the teaching view visually centers square pupil cards within existing desk bounds. For old layouts with narrow/short desks, these cards may be smaller; use zoom or edit the room layout.

Rooms can be renamed, duplicated or deleted if unused (at least one room is retained so the old class wizard and backups remain compatible). Editing a shared room does not change a class's room assignment. Assign a room using the room picker in teaching mode or during class setup. Saved seating variants require the original room and unchanged layout.

## Teaching
Tap a present, in-class pupil to add a participation tick. Use the pupil details icon for a panel with lesson actions, strategies and details. Multiple flag icons include abbreviations; MED is added to the flag categories. Medical records remain in Bromcom; MED is only a flag. Edit strategies individually (existing notes are kept as newline-separated text).

Warning 1 = warning; warning 2 = marked for removal. The app does not notify Bromcom or automatically remove a pupil. Warnings can be corrected. Pupils marked absent, out of class or removed are excluded from selection. Use Out of class to see active visits across classes. Toilet thresholds default to green below 3 minutes, amber 3–5 minutes, red over 5 minutes, with adjustable global/individual thresholds and a visible optional red alert on the toolbar. Elapsed time is calculated from stored timestamps, not a background process. There are no OS notifications. A red indicator is a prompt to check whereabouts, not a conclusion of truancy. Other movement reasons: Medical, Pastoral, Office, Other.

End lesson asks for confirmation and saves participation, attendance, behaviour and movement events. Open visits are stored as NOT RETURNED, including elapsed time to the end of the lesson; no false return is recorded. Live status resets. The current class's ongoing events survive app reopening once saved. Undo action addresses the most recent live event; finished movements can be voided from history. Voided warning/movement events remain visible with a correction marker and are excluded from summaries.

## Insights
Choose a class, filter by pupil and date range. Reports include participation, absence, warnings, removals, movement, toilet duration, visits over threshold, and visits not returned. Export a CSV or copy a factual summary. Historical 3.8 lessons have no retrospective warning or movement data. Existing history is not deleted. Reports are supplementary records; Bromcom is the official record. No staff/parent communication is sent by the app.

Home includes search, sorting, favourites and an in-progress indication. Class pupils panel includes pupil search and saved seating plans. Focus mode hides secondary tools; no long-press gestures or audio/OS notifications are introduced in this version.

## Storage and safeguards
IndexedDB seating-vault version 1, AES-GCM sealed record and old backup formats retained; new fields are additive. Privacy mode hides pupil names/photos/flags, behaviour and movement indicators, and prevents access to individual reporting panels. Device mode stores the key with ciphertext and is not independent protection from malicious app code or access to an unlocked browser. No external services, tracking, automatic sync or pupil data upload added. Manual school OneDrive backups only. Real pupil data (especially behaviour, movement and medical flags) requires Trust approval and independent security review. Test on fictional data until then.

## Testing status
JavaScript syntax and fictional mocked-DOM model checks passed for fresh empty data, independent room opening, 32-seat geometry, warning/removal/undo, exclusion from questioning, timer boundaries, active movement persistence, return, lesson archive, previous core seating/attendance/history/CSV parsing, encryption and restored backup compatibility. Physical iPad rendering, Apple Pencil gestures, imports, clipboard, offline service worker, actual IndexedDB migration and browser reload behaviours need device acceptance tests. No real pupil data accessed and no GitHub changes published.

## 3.9.1 iPad layout and alert fixes
- Fit all now fills both available width and height in teaching mode. The independent room editor keeps the original room aspect ratio. Fit width and manual zoom remain available.
- Square teaching cards expand within safe neighbor/room/furniture bounds without changing stored desk positions. Dense or irregular rooms may still need zoom. The card uses a compact bounded layout; if there are too many flags, the remaining flags are represented by a +N indicator and remain visible in the pupil panel. Very small cards prioritize the name instead of the photo.
- Pupil action buttons have textual labels and muted colors: green participation/return, amber W1, red W2, distinct movement colors.
- Overdue toilet visits trigger an in-app banner across classes, with Acknowledge or Mark returned. Acknowledgement is stored on the visit; it does not stop the timer. In-app visual alerts only, no sound or background OS notifications.
- Model regression tests and a geometric non-overlap check at 1140 x 600 CSS pixels passed for all 32 split-block seats (106–107 px each). An overdue test verifies acknowledgement suppresses the banner while the pupil remains out. Actual iPad visual layout, text fitting and touch input remain to be checked.

## 3.9.2 tidy interface and complete backups
Routine labels now say Pupil name, Pupil photo and Local workspace. The test-release and school data approval notice remain in Settings and storage security warnings. No real pupil data should be used before school approval and security review.

Settings > Appearance & classroom defaults saves preferred Fit all/Fit width, open classes in focus mode, startup privacy and snap preference. These preferences are part of the same encrypted local database and exported backup. The focus preference applies when opening a class and privacy preference when reopening the app. Manual zoom, current focus/privacy toggles, room/editor selection and row-move mode are temporary. All earlier editable flags, timer thresholds, favourites, classrooms and seating plans remain persistently saved.

Back up now presents two explicit formats: standard readable JSON or optional separately passphrase-encrypted JSON. One complete, timestamped file contains all app data, photos, settings, current lesson records and rooms. Save to the approved school OneDrive folder via the file picker. Confirm only once saved. A standard backup must stay in approved school storage. Restore replaces the current workspace, not merges it; your local storage authentication mode and key are not exported or changed by restoration. No GitHub, OneDrive auto-sync or additional external services.

The model tests additionally verified appearance preferences restored from an AES-GCM snapshot along with room names, and the backup choice panel opens. Actual file picker, iPad rendering, local browser storage and OneDrive restore must be acceptance-tested on the device using fictional records.

## 3.9.3 reset workspace
Settings > Reset workspace presents two deliberate destructive operations:
- Start new academic year: remove all class-linked pupil data, photos, strategies, seating variants, current and historical lesson records. Keep room layouts/furniture, custom flag categories and icons, timer thresholds and appearance defaults.
- Reset entire workspace: clear all user-created classes and rooms/preferences; retain one empty default standard classroom template. Both operations preserve the current local authentication mode and encryption key, previously exported backups and deployment files.

The reset screen offers a complete backup first. Acknowledgement plus typed confirmation (NEW YEAR or RESET) is required. Save the previous academic year's backup to approved school storage and follow school retention rules. Reset writes a replacement sealed record atomically before updating the in-memory workspace. The model tests covered successful year and full resets, the unchanged key, and a simulated failed write preserving old data. Physical iPad testing of IndexedDB and restore is still required with fictional pupils.

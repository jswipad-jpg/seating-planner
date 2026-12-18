# ClassView 3.9 — fictional-data test release

## Install
Before updating, export a backup from 3.8 and confirm you can locate it. Replace the six application files in your existing GitHub Pages repository, keeping the same URL and browser storage. Do not upload any pupil data, backup or photo sheet to GitHub. Reload online; Settings should show 3.9. Do not clear browser data to refresh.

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

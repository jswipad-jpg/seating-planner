# ClassView 3.18.0 — fictional-data test release

## Install
Before updating, export a backup from your currently installed version and confirm you can locate it. Replace the six application files in your existing GitHub Pages repository, keeping the same URL and browser storage. Do not upload any pupil data, backup or photo sheet to GitHub. Reload online; Settings should show 3.18.0. Do not clear browser data to refresh.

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

## 3.9.4 pupil navigation and popup controls
The Lesson, Strategies and Details tabs use the same header and remain available in the pupil details editor and strategy editor. Save changes stays in Details; unsaved form or strategy changes prompt before switching tabs or closing. The class setup editor retains its original wizard workflow.

Popups now have a persistent top Close button, with the contents scrolling inside the dialog rather than hiding the close control at the bottom of a long panel. Class setup and confirmation messages also have explicit close controls. Closing a confirmation cancels that action. Closing is blocked only during a pending workspace reset/storage operation.

Mocked-DOM regression tests confirmed all three pupil tabs in Details, cancellation of a tab change with unsaved edits, successful tab navigation after confirmation, explicit dialog closure, and the existing reset/storage/seating tests. Actual touch scrolling and popup dismissal must still be checked on iPad.

## 3.9.5 popup dismissal
Unified opening and dismissal for all panels, with an explicit hidden state and safe handling of stale edit guards. Close cancels confirmations, and unsaved pupil edits still require confirmation. No storage format changes.

## 3.10.0 flags and cover PDFs
All pupil flags remain in the card. Dense cards reduce portrait size and scroll their flag region if space is genuinely insufficient; tap flags to open teaching strategies. Cover PDF is accessible from class cards and the normal teaching toolbar (exit focus first). Select photo, flag and strategy inclusion. All PDF creation is local and works offline; exported PDFs are unencrypted. Each landscape A4 page carries the ClassView logo, generated date/time, page number and confidentiality notice. Names, photos (if selected), and flags where space permits are on the map; full flags and strategies (if selected) are on seat-numbered two-column reference pages. The reference pages include all pupils, flags and teaching strategies selected, with seat numbers and unseated pupils. No storage schema changes.

## 3.10.1 refreshed cover document
Modern, print-friendly ClassView-branded layout with rounded seat cards, consistent typography, actual portraits, coloured flag tags and a compact confidentiality footer. Reference pages omit pupils with no selected information unless unseated or the name could not fit on the plan. All selected flags and strategies remain on the reference pages; very dense seats may refer to the reference pages for flags. Generated locally, without changes to storage.

## 3.10.2 uniform cover cards and separate export choices
Fixed portrait, name and flag areas on ordinary seating cards; unusually long names may use a smaller size or refer to the pupil information page. Reference cards match seating cards. Choose Without strategies or With strategies directly in the export panel. Flags and photos remain separate controls. Without strategies never prints strategy notes; flag references remain available if flags are selected.

## 3.10.3 consistent PDF font
Inter is embedded in the app for offline PDF creation. Pupil names use regular weight, not heavy bold. The font is loaded before generating a PDF; other scripts use available fallback glyphs if necessary. No changes to the app interface or storage.

## Inter font licence
Copyright 2020 The Inter Project Authors (https://github.com/rsms/inter)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
https://scripts.sil.org/OFL


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.

## 3.11.0 individual lesson rewards
End lesson opens a lesson summary and optional individual draw. Default thresholds: 2 ticks for praise (50% chance); 3+ ticks for praise (50%), bonus (25%) or no reward (25%). Settings allow custom names, thresholds and probabilities. Absent pupils are excluded. Privacy mode prevents individual reveal. Results can be revealed individually or together; pending rolls are saved locally and reused on reopening. Saving rewards closes the lesson and records each draw outcome with ticks in history and CSV, not actual MIS issuance. New academic year retains reward settings; full reset restores defaults. Cover PDF no longer includes the seat-reference explanatory footer sentence.

## 3.12.0 follow-ups
Pupil Lesson panel has Add follow-up. Categories: positive home contact, pastoral/friendship, behaviour, learning/support, safeguarding administration, other. Routine reminders support a short optional next-action note; pastoral and safeguarding have no free-text field. Safeguarding reminders require confirmation of immediate action/reporting and are not CPOMS records. Outstanding and completed reminders are available across classes in Follow-ups, with filters and mark done/reopen/delete. The end-lesson summary links to class follow-ups. Data stays in existing local storage and workspace backups, and is excluded from cover PDFs and lesson history CSV. Pupil/class deletion and workspace resets remove associated reminders. Privacy mode blocks details and hides the count.

## 3.13.0 follow-up notes and seating pair reasons
Pastoral and safeguarding follow-ups now have optional free-text notes (500 characters). Safeguarding still requires immediate action/reporting confirmation; the app is not the safeguarding case record. Notes are kept on the follow-up list, not cover PDFs or history exports. Keep apart now has a pupil-by-pupil editor with a reason selection. Pairings are visible from either pupil, existing restrictions remain effective, and reasons appear in the private Strategies panel. Pairing records are removed when a pupil is deleted and follow the existing backup/reset behaviour.

## 3.14.0 pupil picker and no cold call
Select pupil opens a prominent pupil card with a Record answer button, teaching strategies, select another and close without tick. A record action adds one tick and returns to the seating plan. No cold call is a distinct pupil preference, shown as an NC icon/label in teaching mode and hidden in privacy mode. Set it manually on new pupils, edit details, review as a class, or select it in class list/strategy CSV and Word photo sheet import previews. Some common phrases are suggested from text during CSV import, but all options remain editable; review the full class manually. No cold call pupils are excluded from random questions only, not manual ticks or rewards.

## 3.14.1 cover export reliability
Embedded font load is optional and times out safely; the PDF falls back to a native sans-serif face. Photos decode one at a time and each page is compressed immediately, then its canvas is released. If a canvas or JPEG encoder fails, the export retries at lower resolution. Unavailable photos fall back to initials; unavailable logo uses the grid mark. Safe error codes distinguish canvas (01), JPEG (02), PDF assembly (03) and other (04). The app still generates the PDF locally and retains the same data and storage key.

## 3.15.0 teaching and management separation
Teaching toolbar retains attendance, selection, manual swaps, movement, undo and end lesson. Class cards lead to Manage class, which groups pupil setup, classroom/seating setup, imports, history and cover exports. Normal teaching header includes Find pupil and Manage class; these are hidden in focus mode. Classroom assignment, regeneration and clearing are management actions. Pupil Strategies and the random selection popup now have a derived ClassView strategies section for no cold call, front row, locked seat, keep-apart reasons and keep-together names. The imported/manual strategies remain editable; derived strategies update whenever settings change. The with-strategies cover PDF also includes no-cold-call, front-row and locked-seat guidance; no named seating restrictions or reasons are exported.

## 3.16.0 classroom interaction and setup
Tap an occupied seat in teaching mode to open pupil actions. The first action is Record answer, which records exactly one tick and closes the panel; Close or tapping the backdrop dismisses without recording a tick. Privacy mode opens an anonymous seat-only participation panel. Attendance and swap modes retain their original tap actions. Pupil detail and strategy saves close the panel after local save succeeds, and unsaved edits are still guarded. Keep-apart restrictions support a shared optional reference note, visible from either pupil, alongside the categorical reason. Notes are intentionally omitted from cover PDF system strategies. Use brief references instead of copying sensitive correspondence. Class setup progresses through 12 single-topic screens; subject, year, colour and classroom use choices; custom subject/year are supported. Skip optional sections or save and exit, then use Manage class. Completing a lesson returns Home and clears live status; opening a class for teaching starts a fresh lesson. No change to encryption/storage keys or backup envelope.

## 3.17.0 temporary and permanent seat swaps
In Swap seats, tap two occupied seats or an occupied and empty seat. Choose Just this lesson, Permanent change or Cancel. Lesson-only seating survives reopening and is restored when the lesson is finished; Restore normal seating in the swap toolbar reverts it early. Undo restores both the temporary arrangement and the permanent baseline. Permanent swaps on seats not affected by existing temporary moves remain available. If a chosen seat has a temporary move, restore usual seats before making a permanent change there. Regeneration, room reassignment, placing previously unseated pupils, replacing class lists, and layout edits in rooms with temporary changes require normal seating to be restored first. Saved plans and cover PDFs use usual seating. Existing backups remain readable. Do not downgrade while a temporary seating plan is active.

## 3.18.0 guided pupil review and behaviour reasons
Class setup now shows one pupil at a time at Seating requirements. Review name/photo, imported strategies, flags and current generated strategies; confirm front-row/no-cold-call/locked-seat options and named keep-apart/together preferences. Swipe the photo/name area or use Previous/Next; edits are committed on navigation, including Save & exit. A front-row wording hint is only a suggestion, not an automatic seating rule. The final pupil advances to Arrange seating. Generate seating uses a constrained, bounded search and automatically opens a visual preview on success. If no valid plan is found, an error explains the problem without advancing or changing the existing plan. Finish without generating and manual arrangement are still available.
Settings are grouped by teaching and behaviour, pupils and classroom, privacy and security, backup and restore, and workspace. Warning and removal reasons can be edited; the teacher selects the category (or Not specified) and can add a factual note before saving. Reasons/notes are stored in lesson history and CSV export, not cover PDFs. Existing records retain their original reason even if a reason is renamed. A year reset keeps the reason list; full reset restores defaults. No change to storage keys or backup envelope. Test with the previous fictional import pack. Actual iPad gestures and layout require device testing.

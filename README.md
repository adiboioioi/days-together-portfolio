<div align="center">

# Days Together

**A private Android journal for couples to save photos, notes, and the dates that matter.**

[![Android 11+](https://img.shields.io/badge/Android-11%2B-0A6B5C?style=for-the-badge&logo=android&logoColor=white)](#current-test-build)
![Java 17](https://img.shields.io/badge/Java-17-141A16?style=for-the-badge&logo=openjdk&logoColor=white)
![Local-first](https://img.shields.io/badge/Storage-Local--first-0A6B5C?style=for-the-badge)
![Portfolio](https://img.shields.io/badge/Project-Portfolio-24292F?style=for-the-badge&logo=github&logoColor=white)

**[Current test build](#current-test-build)** · [Walkthrough](#walkthrough) · [Release history](#release-history) · [Engineering](#engineering) · [Privacy policy](https://sites.google.com/view/days-together-privacy/home)

*Portfolio showcase with fictional entries, sample photos, and selected Java excerpts.*

</div>

> **Source availability.** I keep the full Android source private to reduce the risk of unauthorized republication of the Google Play release. This portfolio includes selected Java excerpts for technical review.

## Current test build

[Download the latest Android 11+ test APK (v15)](downloads/Days-Together-Android-11-Test-v15.apk?raw=true)

This build is **0.1.2 (version code 15)** and installs alongside the Google Play app. It includes the redesigned Calendar shortcut bar, sharper Timeline photos, matte pulsing skeleton loaders, non-squishing shared photo transitions, fixed Timeline search reveal, floating Undo banner for photo removal, and staged Google Drive backup progress.

Google Drive sign-in uses the Android OAuth registration for the test app. While the Google Cloud consent screen is in Testing, use a Google account listed as a test user.

**APK SHA-256** `6560fb79b817b89abfd9f0cbc80dbfbc39a112d7da2faee6fbb57a8ef2273d2d`

## Walkthrough

<p align="center">
  <a href="screenshots/home.png"><img src="screenshots/home.png" alt="Days Together Home with a coastal photo and the day counter" width="230"></a>
  <a href="screenshots/memory.png"><img src="screenshots/memory.png" alt="A fictional picnic memory with a photo, caption, and journal note" width="230"></a>
  <a href="screenshots/calendar.png"><img src="screenshots/calendar.png" alt="Monthly calendar with hearts marking dates that have saved memories" width="230"></a>
</p>

<p align="center">
  <a href="screenshots/timeline.png"><img src="screenshots/timeline.png" alt="Searchable timeline with fictional entries in date order" width="230"></a>
  <a href="screenshots/milestones.png"><img src="screenshots/milestones.png" alt="Countdowns for an anniversary and fictional upcoming dates" width="230"></a>
  <a href="screenshots/back-to-top.png"><img src="screenshots/back-to-top.png" alt="Timeline scrolled down with the Back to top button visible" width="230"></a>
</p>

Screenshots show the current Android interface using fictional entries, dates, and sample photos. The [short video walkthrough](walkthrough.mp4) shows the original portfolio demo.

## The journal

- Save notes and photos by date, then find them through the calendar or by searching the timeline.
- Pick a rotating set of Home photos or pin a favorite. Add dates and birthdays to see their countdowns.
- Switch between English and Simplified Chinese.
- Create and restore passphrase-protected backups. The current test build also supports automatic encrypted backup to a connected Google Drive account.

## Release history

The timeline starts with the earliest build I could verify. The November dates come from saved Android builds and project notes. Public commits mark the portfolio milestones from December onward.

| Date | Build or milestone | What changed |
| --- | --- | --- |
| 9 Nov 2026 | Private Android prototype, 1.4 | The earliest APK I could verify has a day counter and Home photo, a swipeable calendar with hearts on saved days, and journal entries with notes and photos. The editor could suggest photos taken on the selected date. |
| 24 Nov 2026 | Private Android prototype, 1.18 | A later saved APK documents another round of personal builds before Days Together split into its own demo. |
| 2 Dec 2026 | Standalone Days Together demo | Created a separate Android demo with fictional memories and sample photos. It had a day counter, calendar, photo timeline, English and Simplified Chinese UI, and passphrase-protected backup and restore. Published the [first portfolio walkthrough](https://github.com/adiboioioi/days-together-portfolio/commit/e84d30b). |
| 10 Dec 2026 | Early Google Play bundle, version code 3 | Built and signed the earliest Google Play bundle preserved in my archive. |
| 10 Dec 2026 | Google Play closed test, 0.1.1 (version code 4) | Added rotating Home photos, steadier month swipes, draggable tab navigation, and Android edge-back handling. Journal backups included the Home photo selection. Added a privacy policy link in Settings and documented optional gallery access. [Closed-test notes](https://github.com/adiboioioi/days-together-portfolio/commit/c67751b) |
| 17 Dec 2026 | Closed-test update, 0.1.1 (version code 5) | Added individual Home photo selection, pinning, and memory photo toggles. Improved TalkBack labels and exposed buttons for actions otherwise available by swipe. |
| 19 Dec 2026 | Closed-test build, 0.1.2 (version code 6) | Refined the journal screens and made tab motion interruptible. Added Back to top in Timeline and Milestones, with an immediate jump when Android animations are off. Built and signed the bundle for closed testing and [refreshed the portfolio screenshots](https://github.com/adiboioioi/days-together-portfolio/commit/767f84a). |
| 21 Dec 2026 | Google Drive backup, development builds | Tested Google account connection, encrypted Drive backup and restore, and foreground transfers for large journals. Later test builds added incremental uploads, stable progress spacing, and a way to recheck a paused backup without replacing the local journal. |
| 21 Dec 2026 | Current Android 11+ test build, 0.1.2 (version code 6) | Added Android 11 compatibility, clearer backup stages and completion feedback, and direct photo removal from memories loaded from manual or Drive backups. |
| 27 Dec 2026 | Restore, drafts, and release reliability | Hardened journal restore and draft persistence (`JournalDraft`), tightened backup verification and Drive follow-up scheduling, and added regression tests. |
| 27 Dec 2026 | Calendar navigation and memory editing | Simplified calendar month navigation and added direct Jump to date, plus persistent memory editor controls in English and Simplified Chinese. |
| 27 Dec 2026 | Drive test suite cleanup | Trimmed redundant Drive unit tests and isolated the large legacy restore fixture behind an opt-in Gradle property (`-PjournalLargeBackupTests`). |
| 27 Dec 2026 | Timeline search caching | Cached normalized searchable text per entry so repeated Timeline queries avoid rebuilding date and caption strings. |
| 27 Dec 2026 | Date-filtered photo suggestions in Play | Restored date-filtered **Taken this day** photo suggestions in the Play flavor while keeping the separate **Add photos** picker available. |
| 27 Dec 2026 | Calendar shortcut bar and sharper Timeline photos | Redesigned **Our first day**, **Today**, and **Jump to date** into one quiet segmented bar with live active state on swipe. Switched photo decoding to exact `ImageDecoder.setTargetSize` to eliminate Timeline pixelation. |
| 27 Dec 2026 | Google Play bundle bump, version code 12 | Bumped the Play flavor `versionCode` to `12` (`0.1.2`) for the next closed-test upload. |
| 28 Dec 2026 | Photo loading stability and Drive progress stages | Added fixed-size photo placeholders (`photo_skeleton.xml`), reverse-order **Undo** for photo removal in the memory editor until Save, and staged Drive encryption/upload/index progress (`DriveProgressBar`) with a subtle highlight inside the fill. |
| 28 Dec 2026 | Editor order, Undo banner, skeletons, and shared transition (version code 14) | Moved **Taken this day** above added photos, replaced the inline Undo button with a floating bottom banner, animated photo and Timeline search skeletons, added fade-in for search results, and added a shared photo transition from Timeline cards into memory pages. |
| 28 Dec 2026 | Search viewport fix, matte skeletons, and non-squishing morph (version code 15) | Fixed Timeline search hiding results after closing the keyboard, replaced flashing Timeline entry cards with matte pulsing skeleton loaders that reveal one by one, and replaced non-uniform shared-image scaling with a `Canvas`-clipped morph from `CENTER_CROP` to `FIT_CENTER` without altering Timeline previews. |

## Engineering

- **Local storage.** The app keeps the journal on the device and uses Android’s `AtomicFile` to save snapshots.
- **Photo access.** Manual import uses a system picker. Date-based suggestions use the gallery access the user grants and process photo dates and previews on the device.
- **Motion and accessibility.** The native tab bar carries release velocity into its spring. Visible tab buttons and Back to top keep key actions available without gestures.
- **Backup encryption.** The app derives a key from the passphrase using PBKDF2-HMAC-SHA256 and encrypts backups with AES-GCM.

- **Optional Drive backup.** Development builds keep journals usable offline and upload encrypted backups to the app’s private folder in the user’s Drive. After the first backup, a note edit sends the updated journal index. New photos upload in batches.

[Read the engineering notes and Java excerpts](engineering-notes.md).

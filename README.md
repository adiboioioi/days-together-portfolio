<div align="center">

# Days Together

**A private Android journal for couples to save photos, notes, and the dates that matter.**

![Platform: Android 13+](https://img.shields.io/badge/Android-13%2B-287A55?style=for-the-badge&logo=android&logoColor=white)
![Language: Java 17](https://img.shields.io/badge/Java-17-A34B74?style=for-the-badge&logo=openjdk&logoColor=white)
![Storage: On device](https://img.shields.io/badge/Storage-On%20Device-684C84?style=for-the-badge)
![Project: Portfolio](https://img.shields.io/badge/Project-Portfolio-424A5D?style=for-the-badge)

[Walkthrough](#walkthrough) · [Release history](#release-history) · [Engineering](#engineering) · [Privacy policy](https://sites.google.com/view/days-together-privacy/home)

</div>

> **Source availability.** I keep the full Android source private to reduce the risk of unauthorized republication of the Google Play release. This portfolio includes selected Java excerpts for technical review.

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
- Create and restore passphrase-protected backups.

## Release history

### Current build · 0.1.2 (version code 6)

- **Journal screens.** Updated typography, spacing, and controls across Home, Calendar, Timeline, Milestones, and Settings.
- **Navigation.** The bottom-tab highlight tracks the drag and settles with a spring. Tab changes can be interrupted, and the app respects the Android animation setting.
- **Long lists.** Timeline and Milestones show a Back to top button after scrolling. It jumps straight to the top when Android animations are off.
- **Photo selection.** Add, remove, and pin Home photos. Toggle photos in a memory with clearer TalkBack labels and selection states.

### Initial portfolio demo

The initial demo had a day counter with one Home cover, a calendar and photo timeline, date-based notes and photos, English and Simplified Chinese, and passphrase-protected backup and restore.

### Google Play closed-test build · 0.1.1 (version code 4)

- **Home photos.** Choose multiple photos for the background. On a fresh launch, the app picks a different photo from the last launch when two or more are available. Journal backups include the whole Home photo selection.
- **Calendar and Timeline.** Swipe between calendar months while the legend stays in place. Tabs slide horizontally, and additional Timeline cards fade in as they enter view while scrolling.
- **Bottom navigation.** Tap a tab or drag the highlight across the bar. Nearby icons lift and grow slightly as the highlight moves. Android’s edge-back gesture returns within the app, and a second Back on Home closes it.
- **Photo suggestions.** After optional gallery access, **Taken this day** shows matching thumbnails. Tap a photo to add it to the current memory. On supported Android versions, users can grant access to selected photos.
- **Privacy.** Photo matching and previews run on the device. The [privacy policy](https://sites.google.com/view/days-together-privacy/home) is available in Settings and explains gallery access and how to revoke it.

Version 4 was prepared for Google Play closed testing. A separate usability APK uses fictional data for first-tap feedback on the main flows.

## Engineering

- **Local storage.** The app keeps the journal on the device and uses Android’s `AtomicFile` to save snapshots.
- **Photo access.** Manual import uses a system picker. Date-based suggestions use the gallery access the user grants and process photo dates and previews on the device.
- **Motion and accessibility.** The native tab bar carries release velocity into its spring. Visible tab buttons and Back to top keep key actions available without gestures.
- **Backup encryption.** The app derives a key from the passphrase using PBKDF2-HMAC-SHA256 and encrypts backups with AES-GCM.

[Read the three Java excerpts](engineering-notes.md).

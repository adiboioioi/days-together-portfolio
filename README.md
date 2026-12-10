<div align="center">

# Days Together

**A native Android journal for saving memories by date.**

![Platform: Android 13+](https://img.shields.io/badge/Android-13%2B-287A55?style=for-the-badge&logo=android&logoColor=white)
![Language: Java 17](https://img.shields.io/badge/Java-17-A34B74?style=for-the-badge&logo=openjdk&logoColor=white)
![Storage: On device](https://img.shields.io/badge/Storage-On%20Device-684C84?style=for-the-badge)
![Project: Portfolio](https://img.shields.io/badge/Project-Portfolio-424A5D?style=for-the-badge)

[Walkthrough](#walkthrough) · [Release history](#release-history) · [Engineering](#engineering) · [Privacy policy](https://sites.google.com/view/days-together-privacy/home)

</div>

> **Source availability.** I keep the full Android source private to reduce the risk of unauthorized republication of the Google Play release. This portfolio includes selected Java excerpts for technical review.

## Walkthrough

<p align="center">
  <a href="screenshots/home.png"><img src="screenshots/home.png" alt="Home screen with the journal cover and day counter" width="275"></a>
  <a href="screenshots/timeline.png"><img src="screenshots/timeline.png" alt="Timeline showing fictional journal entries and sample photos" width="275"></a>
</p>

[View or download the short Android walkthrough](walkthrough.mp4).

The screenshots and walkthrough show the original portfolio demo with fictional memories and sample photos. The closed-test build changes are listed below.

## The journal

- Save notes and photos by date and revisit them on a photo timeline.
- Switch between English and Simplified Chinese.
- Create and restore passphrase-protected backups.

## Release history

### Initial portfolio demo

The initial demo had a day counter with one Home cover, a calendar and photo timeline, date-based notes and photos, English and Simplified Chinese, and passphrase-protected backup and restore.

### Google Play closed-test build · 0.1.1 (version code 4)

- **Home photos.** Choose multiple photos for the background. On a fresh launch, the app picks a different photo from the last launch when two or more are available. Journal backups include the whole Home photo selection.
- **Calendar and Timeline.** Swipe between calendar months while the legend stays in place. Tabs slide horizontally, and additional Timeline cards fade in as they enter view while scrolling.
- **Bottom navigation.** Tap a tab or drag the highlight across the bar. Nearby icons lift and grow slightly as the highlight moves. Android’s edge-back gesture returns within the app, and a second Back on Home closes it.
- **Photo suggestions.** After optional gallery access, **Taken this day** shows matching thumbnails. Tap a photo to add it to the current memory. On supported Android versions, users can grant access to selected photos.
- **Privacy.** Photo matching and previews run on the device. The [privacy policy](https://sites.google.com/view/days-together-privacy/home) is available in Settings and explains gallery access and how to revoke it.

Version 4 was prepared for Google Play closed testing. Open testing is a separate track that becomes available after Google Play grants production access. A separate usability APK uses fictional data for first-tap feedback on the main flows.

## Engineering

- **Local storage.** The app keeps the journal on the device and uses Android’s `AtomicFile` to save snapshots.
- **Photo access.** Manual import uses a system picker. Date-based suggestions use the gallery access the user grants and process photo dates and previews on the device.
- **Backup encryption.** The app derives a key from the passphrase using PBKDF2-HMAC-SHA256 and encrypts backups with AES-GCM.

[Read the three Java excerpts](engineering-notes.md).

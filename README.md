<div align="center">

# Days Together

**A native Android journal for saving memories by date.**

![Platform: Android 13+](https://img.shields.io/badge/Android-13%2B-287A55?style=for-the-badge&logo=android&logoColor=white)
![Language: Java 17](https://img.shields.io/badge/Java-17-A34B74?style=for-the-badge&logo=openjdk&logoColor=white)
![Storage: On device](https://img.shields.io/badge/Storage-On%20Device-684C84?style=for-the-badge)
![Project: Portfolio](https://img.shields.io/badge/Project-Portfolio-424A5D?style=for-the-badge)

[Walkthrough](#walkthrough) · [Engineering](#engineering)

</div>

> **Source availability.** I keep the full Android source private to reduce the risk of unauthorized republication of the Google Play release. This portfolio includes selected Java excerpts for technical review.

## Walkthrough

<p align="center">
  <a href="screenshots/home.png"><img src="screenshots/home.png" alt="Home screen with the journal cover and day counter" width="275"></a>
  <a href="screenshots/timeline.png"><img src="screenshots/timeline.png" alt="Timeline showing fictional journal entries and sample photos" width="275"></a>
</p>

[View or download the short Android walkthrough](walkthrough.mp4).

The recording opens on Home, moves to Timeline, and opens a fictional memory. The sample entries and photos were created for this demo.

## The journal

- Save notes and photos by date and revisit them on a photo timeline.
- Switch between English and Simplified Chinese.
- Create and restore passphrase-protected backups.

## Engineering

- **Local storage.** The app keeps the journal on the device and uses Android’s `AtomicFile` to save snapshots.
- **Photo access.** Android’s photo picker grants access to the images the user selects.
- **Backup encryption.** The app derives a key from the passphrase using PBKDF2-HMAC-SHA256 and encrypts backups with AES-GCM.

[Read the three Java excerpts](engineering-notes.md).

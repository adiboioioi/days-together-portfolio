# Engineering notes

These excerpts include code from the initial Days Together portfolio demo. The screenshots and recording use fictional data. The [release history](README.md#release-history) covers the closed-test build.

## Persist a journal snapshot

The journal stores entries as JSON in app-private storage. Android’s `AtomicFile` handles the file replacement. The store verifies the bytes before updating its in-memory snapshot.

```java
void commit(Snapshot snapshot) throws IOException, JSONException {
    byte[] bytes = encode(snapshot).toString().getBytes(StandardCharsets.UTF_8);
    FileOutputStream output = journal.startWrite();
    try {
        output.write(bytes);
        journal.finishWrite(output);
    } catch (IOException error) {
        journal.failWrite(output);
        throw error;
    }
    if (!Arrays.equals(bytes, journal.readFully())) throw new IOException("Journal write could not be verified");
    setSnapshot(snapshot);
}
```

## Open Android’s photo picker in the initial demo

In the initial demo, users selected one cover photo or multiple photos for a journal entry. The app fell back to the document picker when the Android photo picker was unavailable.

```java
Intent photos = new Intent(MediaStore.ACTION_PICK_IMAGES).setType("image/*");
if (request == PICK_PHOTOS) {
    photos.putExtra(MediaStore.EXTRA_PICK_IMAGES_MAX, MediaStore.getPickImagesMaxLimit());
}
```

The closed-test build supports multiple Home photos. The **Taken this day** feature queries Android’s media library for the current journal date within the access the user grants. The app creates a private copy only after the user adds a photo to the journal or chooses it for Home.

## Derive a backup key

Each export generates a fresh random salt. PBKDF2-HMAC-SHA256 derives a 256-bit key from the passphrase and salt. The backup writer uses the key for AES-GCM authenticated encryption.

```java
private static SecretKeySpec key(char[] password, byte[] salt) throws GeneralSecurityException {
    var spec = new PBEKeySpec(password, salt, 600_000, 256);
    try {
        byte[] bytes = SecretKeyFactory.getInstance("PBKDF2WithHmacSHA256")
                .generateSecret(spec).getEncoded();
        try {
            return new SecretKeySpec(bytes, "AES");
        } finally {
            Arrays.fill(bytes, (byte) 0);
        }
    } finally {
        spec.clearPassword();
    }
}
```

## Back up a journal to Google Drive

Development builds offer optional Drive backup. Notes and photos save in app-private storage first. Android schedules a backup when a network is available. A running upload uses the snapshot it captured at the start, so later edits are picked up by a subsequent backup.

The first incremental backup uploads photos in encrypted batches. Once Drive confirms those batches, the app publishes an encrypted index with the journal data and references to its photos. A note or caption edit updates the index. Adding photos uploads only the new photos and the updated index. Completed batches can be reused after an interrupted upload.

Backups live in the app’s private Drive folder. Restore checks the encrypted index and downloads the photos it references. It asks before replacing an existing local journal. If the app cannot verify that Drive still has the expected backup, it pauses uploads and offers **Check Drive backup**. The earlier full backup format is supported for restore.

Large backups run as Android foreground transfers. Settings shows one progress percentage across preparation and upload. Status text describes preparation, transfer, and confirmation. When Drive confirms the backup, the cloud gains a checkmark and the progress indicator clears. The reserved space keeps the buttons in place. If Drive runs out of space, local saves continue and the last successful backup remains available.

The Android unit tests cover Drive responses, quota failures, progress across batches, and restoring photos after their local filenames have changed. The memory editor uses the same direct photo removal action for original and restored entries. Save applies the removal to the day’s journal. The connected backup and restore flow was also tried on an Android phone in a development build.

## Recent engineering updates (27–28 Dec 2026)

- **Drafts and restore safety.** `JournalDraft` preserves editor state across reloads, while `JournalStore` and `DriveBackupWorker` verify backups and schedule follow-up Drive uploads after saves. The large legacy restore test runs opt-in via `-PjournalLargeBackupTests`.
- **Search and image decoding.** Timeline caches normalized searchable text per entry. Photo previews switched from coarse `setTargetSampleSize` subsampling to exact `setTargetSize` scaling that covers card dimensions (`max(1080, widthPixels - dp(76))` × `dp(158)`) without upscaling past source resolution.
- **Stable loading and Undo.** Photo slots keep fixed preview dimensions with a skeleton drawable (`photo_skeleton.xml`) while decoding. Removing photos in the memory editor pushes them onto an in-memory Undo stack (restored in reverse removal order until Save).
- **Backup progress stages.** `DriveProgressBar` renders real encryption, upload, and index-confirmation progress with a subtle moving highlight inside the reported fill.

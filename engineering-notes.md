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

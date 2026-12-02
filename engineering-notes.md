# Engineering notes

These excerpts are from the Days Together Android journal. The screenshots and recording show a build seeded with fictional data.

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

## Open Android’s photo picker

The app requests access to the photos the user selects. A cover uses single selection, and journal entries allow multiple photos. When the system photo picker is unavailable, the app falls back to the document picker.

```java
Intent photos = new Intent(MediaStore.ACTION_PICK_IMAGES).setType("image/*");
if (request == PICK_PHOTOS) {
    photos.putExtra(MediaStore.EXTRA_PICK_IMAGES_MAX, MediaStore.getPickImagesMaxLimit());
}
```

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

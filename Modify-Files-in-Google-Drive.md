## Getting Started

If you already have a file in Google Drive and need to update it, the library supports two approaches:

- **Modify file metadata** (rename, move between folders, update attributes, etc.)
- **Upload a new version** (keeps version history for improved traceability)

## <span id="modify-file">Modify File Metadata</span>

To update metadata, use the `modify()` entry point in the following form: `.files().modify().metadata(YOUR_GOOGLE_DRIVE_FILE_ID)`

This returns a `GoogleModifyMetadataFileBuilder`, which exposes a fluent API for updating file properties.

```
GoogleDrive testGoogleDrive = new GoogleDrive(testCredentials, userAgentName);
GoogleFileEntity movedFile = testGoogleDrive.files().modify().metadata(remoteFileId)
    .addParentFolders(new List<String>{ destinationFolderId })
    .removeParentFolders(new List<String>{ existingFolderId })
    .setSupportsAllDrives(true)
    .execute();
```

This example removes the file from `existingFolderId` and adds it to `destinationFolderId`. In practice, this “moves” the file to a new location. The file ID remains the same because you are updating the existing file, not creating a new one.

### Other supported metadata updates

The builder also supports common updates such as:

- `setFileName(...)`
- `setMimeType(...)`
- `setDescription(...)`
- `setStarred(...)`
- `setTrashed(...)`

### Custom attributes

You can also attach your own metadata using: `setCustomAttributes(Map<String, Object> values)`

This is useful for storing references such as a Salesforce Record Id, a custom identifier, or any other application-level metadata. These attributes are stored in Google Drive file metadata and can be used later for searching and filtering.

## <span id="new-version">Upload a New Version</span>

You can also upload a **new version** of an existing Google Drive file. This keeps the same file ID while adding a new entry to the file’s version history, which improves traceability and makes it easier to audit changes over time.

This capability is currently **in development** and will be added soon.

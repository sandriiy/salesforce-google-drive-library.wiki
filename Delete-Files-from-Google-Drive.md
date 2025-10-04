# Getting Started

To delete existing files from Google Drive, the library provides the `remove(String fileId)` method under the `files` category. Internally, it uses the Google Drive API method [files.delete](https://developers.google.com/workspace/drive/api/reference/rest/v3/files/delete), which offers a simple and straightforward interface for file deletion.

This call does not return a result. If the operation fails, it will throw an exception.

## Delete File from Google Drive
Permanently deletes a file owned by the user without moving it to the trash. If the file belongs to a shared drive, the user must be an organizer on the parent folder. If the target is a folder, all descendants owned by the user are also deleted.
```java
  GoogleDrive testGoogleDrive = new GoogleDrive(testCredentials, userAgentName);
  testGoogleDrive.files().remove(testFileId)
    .setSupportsAllDrives(true)
    .execute();
```
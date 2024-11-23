# Getting Started

A permission grants a user, group, domain, or the world access to a file or a folder hierarchy. Google Drive API offers a comprehensive set of permission operations, including creating, deleting, listing permissions, transferring file ownership, and more.

Below are the operations supported by the Apex Google Drive library. Note that the main entity when creating a new permission or retrieving a list is an instance of the `GooglePermissionEntity` class, which contains all the possible permission attributes. Additionally, the delete operation does not return a result, so confirming successful deletion can be done by ensuring no errors occur.

## <span id="new-permission">Create a New Permission</span>
Creating new access to a file, folder, or drive is implemented using the [permissions.create](https://developers.google.com/drive/api/reference/rest/v3/permissions/create) method, which supports granting access to one user at a time while specifying their role, type, and email.
```
GoogleDrive testGoogleDrive = new GoogleDrive(testCredentials, userAgentName);
GooglePermissionEntity result = testGoogleDrive.files().permission().create(testFileId)
    .setSendNotificationEmail(true)
    .setTransferOwnership(false)
    .setPrincipalType('user')
    .setPrincipalRole('reader')
    .setPrincipalEmailAddress('test@gmail.com')
    .execute();
```

## <span id="delete-permission">Delete an Existing Permission</span>
Removing access to a file, folder, or drive is implemented using the [permissions.delete](https://developers.google.com/drive/api/reference/rest/v3/permissions/delete) method, which allows you to revoke access for a specific user to a specific file. To do this, you need to specify the file ID and the permission ID, which can be obtained either when creating the permission or by searching for existing permissions.
```
GoogleDrive testGoogleDrive = new GoogleDrive(testCredentials, userAgentName);
testGoogleDrive.files().permission().remove(testFileId, testPermissionId)
    .setDomainAdminAccess(true)
    .setSupportsAllDrives(false)
    .execute();
```
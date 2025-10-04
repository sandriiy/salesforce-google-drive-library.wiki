# Getting Started

A permission grants a user, group, domain, or the world access to a file or a folder hierarchy. Google Drive API offers a comprehensive set of permission operations, including creating, deleting, listing permissions, transferring file ownership, and more.

## <span id="new-permission">Create a New Permission</span>
Creating new access to a file, folder, or drive is implemented using the [permissions.create](https://developers.google.com/drive/api/reference/rest/v3/permissions/create) method, which supports granting access to one user at a time while specifying their role, type, and email.

**Return Type:** GooglePermissionEntity

**Returned fields:** id, displayName, type, kind, permissionDetails, photoLink, emailAddress, role, allowFileDiscovery, domain, expirationTime, teamDrivePermissionDetails, deleted, view, pendingOwner

```
GoogleDrive testGoogleDrive = new GoogleDrive(testCredentials, userAgentName);
GooglePermissionEntity result = testGoogleDrive.permissions().create(testFileId)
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
testGoogleDrive.permissions().remove(testFileId, testPermissionId)
    .setDomainAdminAccess(true)
    .setSupportsAllDrives(false)
    .execute();
```

## <span id="list-permission">List File Permissions</span>
Lists a file's or shared drive's permissions using the [permissions.list](https://developers.google.com/workspace/drive/api/reference/rest/v3/permissions/list) method.

**Return Type:** GooglePermissionSearchResult

**Returned fields:** nextPageToken, kind, permissions (List\<GooglePermissionEntity\>)

```
GoogleDrive testGoogleDrive = new GoogleDrive(testCredentials, userAgentName);
GooglePermissionSearchResult result = testGoogleDrive.permissions().search(testFileId)
    .setMaxResult(10)
    .setFields('emailAddress')
    .setSearchOnAllDrives(true)
    .setNextPageToken(testPageToken) // Use if the first search returned more results than the maximum
    .execute();
```
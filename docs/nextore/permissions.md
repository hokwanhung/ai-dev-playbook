# Permissions

NexTore checks three different things. Passing one does not pass the others.

1. **Functional right.** The API attribute (`RequireFunctionalRight`) decides whether this member may call the operation. It is a module right, not a right on a row.
2. **TreeObject ACL.** Each stored row is a TreeObject. Read, edit, and delete are rights on that object, including rights inherited from the parent folder. `CanDelete` is its own right. Edit does not imply delete.
3. **The member the store call runs as.** `new DBSet<T>(member, unitOfWork)` performs the read or write as that member. The authenticated caller and the service account are different members.

## A functional right does not grant CanDelete

A controller can require a system-admin functional right and still fail on save. `ReplaceList` deletes TreeObjects that are no longer in the new list. NexTore checks `CanDelete` as the member on the `DBSet`. System admin is a functional right. It is not listed on folder ACL groups, and a class with no folder (Lookup is the case that failed) has no editable group to inherit from.

The failure looks like `No deletion permission on object:…`.

The fix that held: keep the functional right on the controller, and construct the `DBSet` for that replace with the module service account so the delete runs as an account that holds `CanDelete`. Do that only for the operation the controller has already allowed. Do not drop the functional-right check and rely on the service account alone.

The same shape is safe without a service account when the caller’s group is in that folder’s editable groups. Training admin on the training-target folder is that case. System admin is not in those folder lists, so a system-admin screen that deletes rows under a domain folder can still fail `CanDelete`.

## Service account

The service account bypasses tree ACL. Use it when:

- The caller is already authorized, and the store operation needs a member that holds the row right (the Lookup replace above).
- A catalogue read must return folders the caller cannot see, and the product rule is that the API, not the tree, decides visibility.

Do not use it as the only gate. A method that accepts any caller and then writes as the service account has skipped both the functional right and the row ACL.

Some seed methods reject every caller except the service account (`UnauthorizedAccessException`). That is a different failure from `CanDelete`. A startup seed should construct the service with the service account. An HTTP action that is supposed to be an admin save should keep its functional right and then use the service account only for the store call.

## Folder permission sets

When code creates a repository folder, the permission input is a set of group rights plus inheritance:

- Editable group setting for the people who create and delete in that folder.
- Read-only group setting for the people who may open it.
- `inheritParentPermissionSettings` when the folder should keep the parent’s rights.
- General access uses the Everyone group. A differently named “general user” group is not the same right, and mixing them leaves the folder closed to the people the parent already allowed.

Inherited rights still have to include `CanDelete` if a later `ReplaceList` runs as that member. Inheritance does not invent a delete right the parent does not have.

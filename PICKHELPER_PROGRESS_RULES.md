# PickHelper progress links

Add this block inside the existing Firestore `match /databases/{database}/documents` block. Preserve the other collections' rules. Check that no broader rule grants access to this collection, since overlapping Firestore rules are additive.

```text
match /pickerProgressShares/{shareId} {
  function hasPickerAccess() {
    return request.auth != null
      && request.auth.token.get('must_change_password', false) != true
      && (request.auth.token.get('picking_helper', false) == true
          || request.auth.token.get('store_admin', false) == true);
  }

  allow create: if hasPickerAccess()
    && shareId.matches('^[A-Za-z0-9]{20}$')
    && request.resource.data.keys().hasAll(['payload', 'expiresAt'])
    && request.resource.data.keys().hasOnly(['payload', 'expiresAt'])
    && request.resource.data.payload is string
    && request.resource.data.payload.size() <= 950000
    && request.resource.data.payload.matches('^[gu][.][A-Za-z0-9_-]+$')
    && request.resource.data.expiresAt is timestamp
    && request.resource.data.expiresAt > request.time
    && request.resource.data.expiresAt <= request.time + duration.value(169, 'h');

  allow get: if hasPickerAccess()
    && shareId.matches('^[A-Za-z0-9]{20}$')
    && resource.data.expiresAt > request.time;

  match /confirmedPicks/{rowId} {
    function sessionIsOpen() {
      return get(/databases/$(database)/documents/pickerProgressShares/$(shareId)).data.expiresAt > request.time;
    }

    allow get, list: if hasPickerAccess() && sessionIsOpen();
    allow create: if hasPickerAccess() && sessionIsOpen()
      && rowId.matches('^[0-9]{1,8}$')
      && request.resource.data.keys().hasOnly(['pick'])
      && request.resource.data.pick is string
      && request.resource.data.pick.size() <= 12000;
  }
}
```

Security rules reject reads after expiration. Delete expired sessions recursively to remove both the link and its confirmations. A Firestore TTL policy on the parent alone does not delete subcollections.

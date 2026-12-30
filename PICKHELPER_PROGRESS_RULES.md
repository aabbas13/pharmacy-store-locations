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
}
```

Security rules reject reads after expiration. Expired documents remain in Firestore until a project administrator deletes them or enables a Firestore TTL policy on `expiresAt` for `pickerProgressShares`. TTL requires billing.

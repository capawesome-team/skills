# Contacts

Capacitor plugin to read, write, and select device contacts.

**Package:** `@capawesome-team/capacitor-contacts`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/contacts.md

**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-contacts@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Android

#### Permissions

Add to `android/app/src/main/AndroidManifest.xml` before or after the `application` tag:

```xml
<!-- Required if you want to read contacts. -->
<uses-permission android:name="android.permission.READ_CONTACTS" />
<!-- Required if you want to write contacts. -->
<uses-permission android:name="android.permission.WRITE_CONTACTS" />
```

`pickContacts(...)` requires `READ_CONTACTS` below Android 17. With the `property` option the user selects a single phone number, email address or postal address, which never requires a permission. Apps that only need contact selection should use that option and omit `READ_CONTACTS`, as required by Google Play's Contacts Permissions policy.

### iOS

#### Privacy Descriptions

Add to `ios/App/App/Info.plist`:

```xml
<key>NSContactsUsageDescription</key>
<string>We need access to your contacts to display them in the app.</string>
```

#### Entitlements

To access the `note` field of a contact, the app must have the `com.apple.developer.contacts.notes` entitlement. See [Apple documentation](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.contacts.notes).
## Usage

### Create a contact

```typescript
import { Contacts, PhoneNumberType } from '@capawesome-team/capacitor-contacts';

const { id } = await Contacts.createContact({
  contact: {
    givenName: 'John',
    familyName: 'Doe',
    phoneNumbers: [
      { value: '1234567890', type: PhoneNumberType.Mobile, isPrimary: true }
    ]
  }
});
```

### Get contacts with pagination

```typescript
const { contacts } = await Contacts.getContacts({
  fields: ['id', 'givenName', 'familyName', 'phoneNumbers'],
  limit: 10,
  offset: 0
});
```

### Pick contacts

```typescript
import { ContactProperty, Contacts } from '@capawesome-team/capacitor-contacts';

const { contacts } = await Contacts.pickContacts({
  fields: ['id', 'givenName', 'familyName', 'emailAddresses'], // Android and iOS only
  multiple: true // On Android only supported on Android 17 and newer
});

// Select a single property. Needs no permission. Android and iOS only.
const result = await Contacts.pickContacts({
  property: ContactProperty.PhoneNumber
});
```

### Update a contact

```typescript
await Contacts.updateContactById({
  id: 'contact-id',
  contact: {
    givenName: 'Jane',
    birthday: null,    // Deletes the field
    note: undefined    // Preserves existing value
  }
});
```

### Delete a contact

```typescript
await Contacts.deleteContactById({ id: 'contact-id' });
```

### Permissions

```typescript
const status = await Contacts.checkPermissions();
await Contacts.requestPermissions();
```

## Notes

- Supports CRUD operations for contacts and contact groups. Groups (`createGroup(...)`, `getGroups()`, `getGroupById(...)`, `deleteGroupById(...)`) are iOS only.
- `ContactProperty` values: `EmailAddress`, `PhoneNumber`, `PostalAddress`. With `property`, the result only contains the `id`, the `displayName` and the selected property, and `multiple` is ignored.
- `pickContacts(...)` rejects with the error code `USER_CANCELED` (`ErrorCode.UserCanceled`) when the user cancels the picker. On the Web, an empty selection counts as canceled. Wrap the call in `try`/`catch` and compare `error.code`.
- `displayCreateContact(...)` and `displayUpdateContactById(...)` reject with the error code `USER_CANCELED` when the user cancels the modal.
- Partial updates: missing properties are preserved, `null` values delete fields, `undefined` values are ignored.
- `getContacts()` does not return photos to avoid performance issues. Use `getContactById()` for individual contact photos.
- Pagination via `limit` (default: 20) and `offset` (default: 0) in `getContacts()`.
- Native modals available: `displayCreateContact()`, `displayContactById()`, `displayUpdateContactById()`.
- Android accounts support via `getAccounts()` and the `account` field on contacts.
- `countContacts()` returns the total number of contacts on the device.

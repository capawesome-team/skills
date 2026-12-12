# Contacts

Access, search, pick, create, update and remove device contacts.

**Package:** `@capacitor/contacts`

**Platforms:** Android, iOS (no Web)
**Documentation:** https://capacitorjs.com/docs/apis/contacts

## Installation

```bash
npm install @capacitor/contacts@2
npx cap sync
```

This installs version 2, the version for Capacitor 9. The plugin has its own version numbers. Read the Capacitor major of the project from `@capacitor/core` in `package.json` and install the package of this table:

| Capacitor | Install |
| --- | --- |
| 9 | `@capacitor/contacts@2` |
| 8 | `@capacitor/contacts@1` |

The plugin has no version for Capacitor 7 or 6.

## Configuration

### iOS

Add to `ios/App/App/Info.plist`. Without this key iOS crashes on the first contacts access:

```xml
<key>NSContactsUsageDescription</key>
<string>We need access to contacts to search, save and remove them.</string>
```

### Android

No change is needed. The plugin declares `READ_CONTACTS` and `WRITE_CONTACTS` in its own manifest, and the manifest merge adds them to the app.

Optional. If the app only uses `pickContactField()`, it needs no contacts permission. Then remove both permissions from the merged manifest in `android/app/src/main/AndroidManifest.xml`. The `<manifest>` tag needs the `xmlns:tools` attribute for this:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.READ_CONTACTS" tools:node="remove" />
    <uses-permission android:name="android.permission.WRITE_CONTACTS" tools:node="remove" />
</manifest>
```

The other methods then reject with `OS-PLUG-CONT-0021`. Google Play has rules for the contacts permissions, see https://support.google.com/googleplay/android-developer/answer/16909972#contacts-permissions. An app that keeps the permissions may need a declaration in the Play Console. Tell the user.

## Usage

```typescript
import { Contacts } from '@capacitor/contacts';

// Search every field for "ada" and return all matches with a phone number
const { contacts } = await Contacts.find({
  fields: ['*'],
  filter: 'ada',
  multiple: true,
  hasPhoneNumber: true,
});

// Create a contact
const saved = await Contacts.save({
  contact: {
    name: { givenName: 'Ada', familyName: 'Lovelace' },
    phoneNumbers: [{ type: 'mobile', value: '+351910000000' }],
    emails: [{ type: 'home', value: 'ada@example.com' }],
  },
});

// Update it (id present -> update)
await Contacts.save({ contact: { ...saved, nickname: 'Countess' } });

// Pick a contact with the native picker. Needs the contacts permission on Android
const picked = await Contacts.pickContact();

// Pick a single phone number, email or address. Needs no contacts permission
const { value, type, displayName } = await Contacts.pickContactField({ field: 'phone' });

// Remove it by id
await Contacts.remove({ id: saved.id! });
```

## Notes

- The plugin has no `checkPermissions()` and no `requestPermissions()`. Each method requests the permission that it needs on its first run. A call rejects with `OS-PLUG-CONT-0020` when the user denies access.
- `pickContactField()` requires version 1.1.0 or newer. It takes `field` (`'phone'`, `'email'` or `'address'`) and resolves with `field`, `value`, `type`, `displayName` and, for an address, `address`. It returns one value, not a full contact.
- `pickContact()` and `pickContactField()` reject with `OS-PLUG-CONT-0006` when the user cancels. On iOS the picker needs no permission. On Android `pickContact()` requests `READ_CONTACTS`.
- `find()`: `fields` is required. `['*']` matches every field, an empty array rejects with `OS-PLUG-CONT-0001`. Without `filter` it returns every contact. `multiple` is `false` by default, so it returns at most one contact. `desiredFields` limits the fields of each returned contact.
- `save()` creates a contact without `id` and updates the contact with that `id`. On update, each field that is present replaces the stored value as a whole, for example all phone numbers. Fields that are left out stay unchanged.
- `remove({ id })` rejects with `OS-PLUG-CONT-0001` when no contact has that `id`.
- A `Contact` has `id`, `rawId` (Android), `displayName`, `name`, `nickname`, `phoneNumbers`, `emails`, `addresses`, `ims`, `organizations`, `birthday` (epoch milliseconds), `note`, `photos`, `categories` and `urls`.
- iOS does not support `note`. It is left out on read and ignored on save. `categories` is read-only and only filled on Android.
- `photos` are read as `type: 'url'` with a reference to the image, never image bytes. On save, pass `type: 'base64'` with base64 data, or `type: 'url'` with a local `file://` or `content://` URI.
- On iOS 18 and later with Limited Access, `find()`, `save()` and `remove()` work on the contacts that the user shared with the app. The pickers always show the full list.
- Error codes: `OS-PLUG-CONT-0000` unknown error, `0001` invalid argument, `0003` pending operation, `0004` I/O error, `0005` not supported, `0006` cancelled, `0020` permission denied, `0021` permission not declared in the Android manifest.
- No Web support.

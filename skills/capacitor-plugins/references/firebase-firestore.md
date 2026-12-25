# Firebase Firestore

Unofficial Capacitor plugin for Firebase Cloud Firestore. CRUD, queries, batch writes, real-time listeners.

**Package:** `@capacitor-firebase/firestore`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/cloud-firestore.md

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/firestore@9 firebase@13
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). In a Capacitor 8 project, run `npm install @capacitor-firebase/firestore@8 firebase@12`. In a Capacitor 7 or 6 project, use `@7` or `@6` with `firebase@11`.

## Configuration

### Android

Optional. To change the version of `com.google.firebase:firebase-firestore`: with version 9, see "Version of an Android library" in [Firebase SDK Setup](firebase-sdk-setup.md). With version 8, set `firebaseFirestoreVersion` in `android/variables.gradle` (default: `26.0.2`).

### iOS

Version 9 supports Swift Package Manager (SPM) only. The check is in [Firebase SDK Setup](firebase-sdk-setup.md) under "iOS dependency manager".

#### Swift Package Manager

- **Version 9:** the plugin needs no `packageOptions` entry. If `capacitor.config.json` (or `capacitor.config.ts`) has a `symlink` entry for `@capacitor-firebase/firestore` under `experimental.ios.spm.packageOptions`, remove it. With Capacitor CLI 9.0.0 the entry stops the iOS build.
- **Version 8:** only if `ios/App/CapApp-SPM/Package.swift` exists. Add the `symlink` entry for `@capacitor-firebase/firestore`. "Swift Package Manager options" in [Firebase SDK Setup](firebase-sdk-setup.md) shows the entry.

### Capacitor Config

Optional. Only to use a Firestore database other than the default one. In `capacitor.config.json` (or `capacitor.config.ts`):

```json
{
  "plugins": {
    "FirebaseFirestore": {
      "databaseId": "YOUR_DATABASE_ID"
    }
  }
}
```

- `databaseId` (string): The ID of the Firestore database to use. Android/iOS only.

## Usage

```typescript
import { FieldValue, FirebaseFirestore } from '@capacitor-firebase/firestore';

await FirebaseFirestore.addDocument({
  reference: 'users',
  data: { first: 'Alan', last: 'Turing', born: 1912 },
});

await FirebaseFirestore.setDocument({
  reference: 'users/Aorq09lkt1ynbR7xhTUx',
  data: { first: 'Alan', last: 'Turing', born: 1912 },
  merge: true,
});

await FirebaseFirestore.updateDocument({
  reference: 'users/Aorq09lkt1ynbR7xhTUx',
  data: {
    born: FieldValue.increment(1),
    updatedAt: FieldValue.serverTimestamp(),
  },
});

const { snapshot } = await FirebaseFirestore.getDocument({
  reference: 'users/Aorq09lkt1ynbR7xhTUx',
});

const { snapshots } = await FirebaseFirestore.getCollection({
  reference: 'users',
  compositeFilter: {
    type: 'and',
    queryConstraints: [
      { type: 'where', fieldPath: 'born', opStr: '==', value: 1912 },
    ],
  },
  queryConstraints: [
    { type: 'orderBy', fieldPath: 'born', directionStr: 'desc' },
    { type: 'limit', limit: 10 },
  ],
});

const callbackId = await FirebaseFirestore.addDocumentSnapshotListener(
  { reference: 'users/Aorq09lkt1ynbR7xhTUx' },
  (event, error) => {
    if (error) {
      console.error(error);
    } else {
      console.log(event);
    }
  },
);
await FirebaseFirestore.removeSnapshotListener({ callbackId });
```

## Notes

- The plugin uses the `firebase` package only on the Web. The bundler of the app still needs it at build time, so keep it in the install command.
- With `firebase@13`, the type check of an app that imports from `firebase/firestore` can fail with `Cannot find namespace 'Temporal'`. Then set `skipLibCheck` to `true` in `tsconfig.json`. With TypeScript 6.0 or newer, `esnext.temporal` in `lib` works too.
- Snapshot listeners use a callback pattern. Each `add...SnapshotListener()` call returns a `callbackId` for `removeSnapshotListener()`. `removeAllListeners()` removes all of them.
- `writeBatch()` supports `set`, `update`, `delete` atomically.
- `FieldValue` has the helpers `increment()`, `serverTimestamp()`, `arrayUnion()`, `arrayRemove()` and `delete()`.
- `getCollectionGroup()` reads all collections with the same ID. It takes the same filters as `getCollection()`.
- `enablePersistence()` must be called before any other Firestore method.
- The `cacheSizeBytes` option of `enablePersistence()` with version 9: the value must be `-1` (no limit) or at least `1048576` (1 MB). A smaller value rejects with `cacheSizeBytes must be -1 or at least 1048576.` A value that is not a whole number is ignored on all platforms, and the default applies. The default is `104857600` (100 MB) on Android and iOS and `41943040` (40 MB) on Web. Version 9 also applies the value on Android. With version 8, Android ignored a value under 2 GiB and used the default of 100 MB.
- Null values with version 9: on Android, a field with the value `null` is part of the data of a document that is read, as on iOS and Web. With version 8 such a field was missing on Android. The same applies to a server timestamp that the server has not confirmed yet. A snapshot listener event for such a pending write has the field with the value `null`. Check code that treats a missing field and a `null` field in different ways.
- Whole numbers with version 9: on iOS, a whole number such as `5` is stored as an integer, as on Android and Web. With version 8, iOS stored a double. The filters `in`, `array-contains` and `array-contains-any` only match documents whose stored number type equals the type of the filter value. Documents that were written on iOS with version 8 keep their doubles until they are written again. If the app uses one of these three filters on a number field, tell the user that the affected documents must be written again with version 9, so that the field holds an integer. Security rules that check the number type see the change too: for a whole number that is written on iOS, `is int` is true and `is float` is false.
- `FieldValue.increment()` with version 9: on Android, a whole operand such as `1` is sent as an integer, as on iOS and Web, so an integer field stays an integer. With version 8, Android sent every operand as a double, and Firestore turns an integer field into a double when it is incremented with a double. So `FieldValue.increment(1)` stored `6.0` on a field with the value `5`. A field that already holds a double stays a double when it is incremented, also with version 9. If the app uses the filters `in`, `array-contains` or `array-contains-any` on such a field, or security rules that check `is int`, tell the user that the field must be set to a whole number once with version 9, so that it holds an integer again.
- Query limits with version 9: the `limit` of a `limit` or `limitToLast` constraint must be a whole number. A query with a fraction as `limit` is rejected on all platforms with `limit is invalid.` A whole number above `2147483647` is treated as `2147483647` on all platforms, because Firestore accepts no larger limit. With version 8, Android cut off a fraction and cut a larger number to its lower 32 bits. On the Web, such a query waited for 10 seconds and returned only the documents from the cache.
- Never pass `Infinity` as the `limit` of a query constraint. On the Web, such a query waits for 10 seconds and returns only the documents from the cache. To get all documents, leave the `limit` constraint out.
- To use a Firebase app other than the default app, pass its name as `appName` to a method. Initialize the app with `initializeApp()` of the Firebase App plugin first (see [firebase-app.md](firebase-app.md)). This needs version 8.7.0 or newer.
- `useEmulator()` default port is 8080. For Android Emulator use host `10.0.2.2`. In a Capacitor 9 project the app needs the `ACCESS_LOCAL_NETWORK` permission on Android 17 or newer. See "Firebase Emulator on Android" in [Firebase SDK Setup](firebase-sdk-setup.md).
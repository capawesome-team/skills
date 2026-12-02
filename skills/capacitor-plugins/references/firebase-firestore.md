# Firebase Firestore

Unofficial Capacitor plugin for Firebase Cloud Firestore. CRUD, queries, batch writes, real-time listeners.

**Package:** `@capacitor-firebase/firestore`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/cloud-firestore/

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/firestore
npx cap sync
```

## Configuration

### Android

Optional. To change the version of `com.google.firebase:firebase-firestore`, set `firebaseFirestoreVersion` in `android/variables.gradle` (default: `26.0.2`).

### iOS

#### Swift Package Manager

Only if `ios/App/CapApp-SPM/Package.swift` exists. Add this entry to `capacitor.config.json` (or `capacitor.config.ts`). It avoids a SwiftPM package identity collision. Keep the `packageOptions` entries of other plugins.

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "packageOptions": {
          "@capacitor-firebase/firestore": {
            "symlink": true
          }
        }
      }
    }
  }
}
```

`packageOptions` requires Capacitor CLI 8.4.0 or newer.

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

- The `firebase` package is only needed on the Web. If the project targets the Web and `package.json` does not list it, run `npm install firebase@12`.
- Snapshot listeners use a callback pattern. Each `add...SnapshotListener()` call returns a `callbackId` for `removeSnapshotListener()`. `removeAllListeners()` removes all of them.
- `writeBatch()` supports `set`, `update`, `delete` atomically.
- `FieldValue` has the helpers `increment()`, `serverTimestamp()`, `arrayUnion()`, `arrayRemove()` and `delete()`.
- `getCollectionGroup()` reads all collections with the same ID. It takes the same filters as `getCollection()`.
- `enablePersistence()` must be called before any other Firestore method.
- `useEmulator()` default port is 8080. For Android Emulator use host `10.0.2.2`.
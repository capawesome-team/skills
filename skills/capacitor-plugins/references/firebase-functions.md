# Firebase Functions

Unofficial Capacitor plugin for Firebase Cloud Functions. Call callable functions by name or URL.

**Package:** `@capacitor-firebase/functions`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/cloud-functions/

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/functions
npx cap sync
```

## Configuration

### Android

Optional. To change the version of `com.google.firebase:firebase-functions`, set `firebaseFunctionsVersion` in `android/variables.gradle` (default: `22.1.0`).

### iOS

#### Swift Package Manager

Only if `ios/App/CapApp-SPM/Package.swift` exists. Add this entry to `capacitor.config.json` (or `capacitor.config.ts`). It avoids a SwiftPM package identity collision. Keep the `packageOptions` entries of other plugins.

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "packageOptions": {
          "@capacitor-firebase/functions": {
            "symlink": true
          }
        }
      }
    }
  }
}
```

`packageOptions` requires Capacitor CLI 8.4.0 or newer.

## Usage

```typescript
import { FirebaseFunctions } from '@capacitor-firebase/functions';

const { data } = await FirebaseFunctions.callByName({
  name: 'helloWorld',
  data: { key: 'value' },
});

const { data: data2 } = await FirebaseFunctions.callByUrl({
  url: 'https://us-central1-YOUR_PROJECT_ID.cloudfunctions.net/helloWorld',
  data: { key: 'value' },
});
```

## Notes

- The `firebase` package is only needed on the Web. If the project targets the Web and `package.json` does not list it, run `npm install firebase@12`.
- `callByName()` supports an optional `region` parameter. Use `callByUrl()` for a function on a custom domain.
- `data` accepts strings, numbers, booleans, arrays and objects.
- `useEmulator({ host, port })` connects to the Cloud Functions emulator. The default port is 5001. For Android Emulator use host `10.0.2.2`.
- For the emulator on Android, enable cleartext traffic in the Capacitor config: `{ "server": { "cleartext": true } }`. Do not ship this setting to production.

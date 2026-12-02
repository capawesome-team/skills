# Firebase App

Unofficial Capacitor plugin for Firebase App. Provides access to the Firebase app name and configuration options.

**Package:** `@capacitor-firebase/app`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/app/

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/app firebase@12
npx cap sync
```

## Configuration

### Android

Optional. To change the version of `com.google.firebase:firebase-common`, set `firebaseCommonVersion` in `android/variables.gradle` (default: `22.0.1`).

### iOS

#### Swift Package Manager

Only if `ios/App/CapApp-SPM/Package.swift` exists. Add this entry to `capacitor.config.json` (or `capacitor.config.ts`). It avoids a SwiftPM package identity collision. Keep the `packageOptions` entries of other plugins.

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "packageOptions": {
          "@capacitor-firebase/app": {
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
import { FirebaseApp } from '@capacitor-firebase/app';

const { name } = await FirebaseApp.getName();
const options = await FirebaseApp.getOptions();
```

## Notes

- `getName()` and `getOptions()` return the name and the configuration of the default Firebase app.

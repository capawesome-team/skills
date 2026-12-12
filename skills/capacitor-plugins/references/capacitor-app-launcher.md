# App Launcher

Check if an app can be opened and open it via URL schemes or package names.

**Package:** `@capacitor/app-launcher`

**Platforms:** Android, iOS
**Documentation:** https://capacitorjs.com/docs/apis/app-launcher

## Installation

```bash
npm install @capacitor/app-launcher@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

## Configuration

### iOS

Declare every URL scheme that is passed to `canOpenUrl()` in `ios/App/App/Info.plist` via `LSApplicationQueriesSchemes`. Use the scheme without `://`. `canOpenUrl()` always returns `false` for a scheme that is not declared.

```xml
<key>LSApplicationQueriesSchemes</key>
<array>
  <string>twitter</string>
</array>
```

### Android

Android 11+ requires declaring the target apps in `android/app/src/main/AndroidManifest.xml` within a `<queries>` tag. Put the tag inside `<manifest>`, outside `<application>`. Declare an app by package name or by URL scheme:

```xml
<queries>
  <!-- Query by package name -->
  <package android:name="com.twitter.android" />
  <!-- Query by url scheme -->
  <intent>
    <action android:name="android.intent.action.VIEW" />
    <data android:scheme="twitter" />
  </intent>
</queries>
```

## Usage

```typescript
import { AppLauncher } from '@capacitor/app-launcher';

const { value } = await AppLauncher.canOpenUrl({ url: 'twitter://timeline' });
const { completed } = await AppLauncher.openUrl({ url: 'twitter://timeline' });

// Android only: use the package name
const { value: installed } = await AppLauncher.canOpenUrl({ url: 'com.twitter.android' });
await AppLauncher.openUrl({ url: 'com.twitter.android' });
```

## Notes

- On iOS an app can only be opened by its URL scheme.
- On Android an app can be opened by its URL scheme or by its package name.

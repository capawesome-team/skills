# App

Handles high-level app state and events including foreground/background transitions, deep links, and back button handling.

**Package:** `@capacitor/app`

**Platforms:** Android, iOS, Web (partial)
**Documentation:** https://capacitorjs.com/docs/apis/app

## Installation

```bash
npm install @capacitor/app@8
npx cap sync
```

This installs version 8, the version for Capacitor 8. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@7` for Capacitor 7 and `@6` for Capacitor 6. Without a version, npm installs version 9, which fails in a Capacitor 8 project.

## Configuration

Only needed to open the app from a custom URL scheme.

### iOS

Register the scheme in `ios/App/App/Info.plist`. Replace `mycustomscheme` with the scheme of the app and `com.getcapacitor.capacitor` with a name for the scheme, such as the bundle ID:

```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleURLName</key>
    <string>com.getcapacitor.capacitor</string>
    <key>CFBundleURLSchemes</key>
    <array>
      <string>mycustomscheme</string>
    </array>
  </dict>
</array>
```

### Android

Add this `intent-filter` inside the `<activity>` tag of `android/app/src/main/AndroidManifest.xml`:

```xml
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="@string/custom_url_scheme" />
</intent-filter>
```

The scheme is the `custom_url_scheme` value in `android/app/src/main/res/values/strings.xml`. The default value is the package name of the app. Change it there.

### Capacitor Config

In `capacitor.config.json` (or `capacitor.config.ts`):

```json
{
  "plugins": {
    "App": {
      "disableBackButtonHandler": true
    }
  }
}
```

- `disableBackButtonHandler` (boolean, default `false`, since 7.1.0): Disable the plugin's default back button handling. Android only.

## Usage

```typescript
import { App } from '@capacitor/app';

App.addListener('appStateChange', ({ isActive }) => {
  console.log('App state:', isActive);
});

App.addListener('appUrlOpen', (data) => {
  console.log('Deep link:', data.url);
});

App.addListener('backButton', ({ canGoBack }) => {
  if (canGoBack) {
    window.history.back();
  } else {
    App.exitApp();
  }
});

const info = await App.getInfo();
const launchUrl = await App.getLaunchUrl();
console.log(launchUrl?.url);
```

## Notes

- `minimizeApp()` and `toggleBackButtonHandler()` are Android-only. `exitApp()` is meant for the Android `backButton` handler.
- The `backButton` event is Android-only. A listener for it disables the default back button behaviour.
- `appRestoredResult` delivers the result of a plugin call when Android closed the app while another activity was open, for example the camera.
- `appUrlOpen` handles custom URL schemes and also Universal Links (iOS) and App Links (Android).
- `pause` and `resume` events exist since 4.1.0. `getAppLanguage()` exists since 8.1.0.
- `getLaunchUrl()` can return `undefined`.

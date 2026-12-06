# Splash Screen

Control display and hiding of splash screen images.

**Package:** `@capacitor/splash-screen`

**Platforms:** Android, iOS
**Documentation:** https://capacitorjs.com/docs/apis/splash-screen

## Installation

```bash
npm install @capacitor/splash-screen@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

## Configuration

Optional. In `capacitor.config.json` (or `capacitor.config.ts`):

```json
{
  "plugins": {
    "SplashScreen": {
      "launchShowDuration": 500,
      "launchAutoHide": true,
      "backgroundColor": "#ffffff",
      "showSpinner": false,
      "androidScaleType": "CENTER_CROP",
      "splashFullScreen": false,
      "splashImmersive": false
    }
  }
}
```

- `launchShowDuration` (number, default `500`): How long the launch splash screen is shown, in ms, when `launchAutoHide` is on.
- `launchAutoHide` (boolean, default `true`): Hide the splash after `launchShowDuration`. Set it to `false` to keep the splash until the app calls `hide()`.
- `launchFadeOutDuration` (number): Fade out duration of the launch splash screen in ms. In version 9, Android and iOS read it. In version 8 and older, only Android reads it. On Android it only works with the Android 12 Splash Screen API. In version 9 the default is `0`. In version 8 and older it is `200`. To keep the fade out of 200 ms in version 9, set `launchFadeOutDuration` to `200`.
- `backgroundColor` (string): `#RRGGBB` or `#RRGGBBAA`.
- `androidSplashResourceName` (string, default `splash`): Android only.
- `androidScaleType` (default `FIT_XY`): `CENTER`, `CENTER_CROP`, `CENTER_INSIDE`, `FIT_CENTER`, `FIT_END`, `FIT_START`, `FIT_XY` or `MATRIX`. Android only.
- `showSpinner` (boolean), `spinnerColor` (string), `androidSpinnerStyle` (default `large`), `iosSpinnerStyle` (default `large`).
- `splashFullScreen` (boolean), `splashImmersive` (boolean), `layoutName` (string), `useDialog` (boolean): Android only.

On launch with the Android 12 Splash Screen API, these options have no effect: `backgroundColor`, `androidSplashResourceName`, `androidScaleType`, `showSpinner`, `androidSpinnerStyle`, `spinnerColor`, `splashFullScreen`, `splashImmersive`, `layoutName`, `useDialog`.

### Android

Optional `android/variables.gradle` variable: `coreSplashScreenVersion` (default: `1.2.0`) for `androidx.core:core-splashscreen`.

To use a splash image with another name than `splash.png`, set `androidSplashResourceName` and change the resource name in `android/app/src/main/res/values/styles.xml`:

```xml
<style name="AppTheme.NoActionBarLaunch" parent="AppTheme.NoActionBar">
    <item name="android:background">@drawable/NAME</item>
</style>
```

## Usage

```typescript
import { SplashScreen } from '@capacitor/splash-screen';

// Hide the splash on app launch, as soon as the app is ready
await SplashScreen.hide();

// Show the splash for two seconds
await SplashScreen.show({ showDuration: 2000, autoHide: true });

// Show the splash until hide() is called
await SplashScreen.show({ autoHide: false });
```

## Notes

- The launch splash uses the Android 12 Splash Screen API with the `androidx.core:core-splashscreen` compatibility library for Android 11 and below. The programmatic `show()` method does not use it.
- The compatibility library can be disabled by changing the parent of `AppTheme.NoActionBarLaunch` from `Theme.SplashScreen` to `AppTheme.NoActionBar` in `android/app/src/main/res/values/styles.xml`. On Android 12+ the API cannot be disabled.
- On Android 12 and 12L, the splash image does not show when the app is started from some third-party launchers, from the app info screen or from an IDE.
- `show()` and `hide()` take `fadeInDuration` and `fadeOutDuration` in ms.

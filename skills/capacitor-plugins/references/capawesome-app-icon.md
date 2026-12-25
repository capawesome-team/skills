# App Icon

Capacitor plugin to change the app icon at runtime by switching between alternate icons the app declares beforehand.

**Package:** `@capawesome/capacitor-app-icon`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/app-icon.md

## Installation

```bash
npm install @capawesome/capacitor-app-icon@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@0.1`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

The plugin cannot add icons dynamically. Every icon you want to switch to must be declared by the app beforehand.

## Configuration

### Android

Each alternate icon is declared as an `<activity-alias>` that points at the launcher activity. The plugin enables the requested alias and disables the others.

In `android/app/src/main/AndroidManifest.xml`, remove the launcher `<intent-filter>` from `.MainActivity`, then add one `<activity-alias>` for the default icon (enabled) and one for each alternate icon (disabled). Exactly one alias must be `android:enabled="true"`.

```xml
<!-- Remove the <intent-filter> from the MainActivity. -->
<activity
    android:name=".MainActivity"
    android:exported="true"
    ... />

<!-- The default icon (enabled). -->
<activity-alias
    android:name=".AppIconDefault"
    android:enabled="true"
    android:exported="true"
    android:icon="@mipmap/ic_launcher"
    android:roundIcon="@mipmap/ic_launcher_round"
    android:targetActivity=".MainActivity">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity-alias>

<!-- An alternate icon (disabled). -->
<activity-alias
    android:name=".Christmas"
    android:enabled="false"
    android:exported="true"
    android:icon="@mipmap/ic_launcher_christmas"
    android:roundIcon="@mipmap/ic_launcher_christmas_round"
    android:targetActivity=".MainActivity">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity-alias>
```

The icon name passed to `setIcon(...)` is the alias name without the leading dot (e.g. `Christmas`). Add the referenced icon resources (e.g. `@mipmap/ic_launcher_christmas`) to the `android/app/src/main/res/mipmap-*` folders.

The system closes the app's task when the alias it was started from is disabled, so the app appears to quit after the change. Pass `relaunch: true` to `setIcon(...)` or `resetIcon(...)` to start the app again with the new icon.

### iOS

Alternate icons are declared as additional app icon sets in the asset catalog. Add one icon set per alternate icon (e.g. `Christmas` and `Halloween`) next to the primary `AppIcon` set in `ios/App/App/Assets.xcassets`.

Then register the names (space-separated) in the build settings of the app target. In `ios/App/App.xcodeproj/project.pbxproj`, add both lines to the `buildSettings` block of **every** build configuration of the `App` target (Debug and Release):

```
ASSETCATALOG_COMPILER_ALTERNATE_APPICON_NAMES = "Christmas Halloween";
ASSETCATALOG_COMPILER_INCLUDE_ALL_APPICON_ASSETS = YES;
```

The icon name passed to `setIcon(...)` is the name of the icon set (e.g. `Christmas`), case-sensitive. The primary icon (`AppIcon`) is restored with `resetIcon(...)`.

**Warning:** Do **not** give an alternate icon set a name that starts with `AppIcon` (e.g. `AppIconChristmas`). On physical devices running iOS 26, such icons are not rendered on the home screen: `setIcon(...)` succeeds, but the system shows a blank placeholder icon. The iOS Simulator is not affected, so test on a real device.

## Usage

```typescript
import { AppIcon } from '@capawesome/capacitor-app-icon';

const isAvailable = async () => {
  const { isAvailable } = await AppIcon.isAvailable();
  return isAvailable;
};

const getCurrentIcon = async () => {
  const { icon } = await AppIcon.getCurrentIcon();
  return icon; // null if the default icon is in use
};

const setIcon = async () => {
  await AppIcon.setIcon({ icon: 'Christmas' });
};

// Android only: start the app again with the new icon.
const setIconAndRelaunch = async () => {
  await AppIcon.setIcon({ icon: 'Christmas', relaunch: true });
};

const resetIcon = async () => {
  await AppIcon.resetIcon();
};
```

## Notes

- `isAvailable()` always resolves to `true` on Android. On iOS it reflects `supportsAlternateIcons`. On Web it resolves to `false`.
- On iOS, `setIcon(...)` and `resetIcon(...)` reject with the error code `UNAVAILABLE` if the system does not allow changing the app icon. Call `isAvailable()` first or handle `UNAVAILABLE`.
- `getCurrentIcon()` returns `null` when the default icon is in use.
- On iOS the system shows a user-visible alert every time the icon changes, and the icon cannot be changed while the app is in the background.
- On Android some launchers apply the new icon only after the app's task is closed. Shortcuts pinned to a now-disabled alias may stop working.
- With `relaunch: true` (Android only), code that runs after the promise resolves may not be executed because the app is restarted.
- Error codes: `CHANGE_FAILED`, `ICON_NOT_FOUND`.

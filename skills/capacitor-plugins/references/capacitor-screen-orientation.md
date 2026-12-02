# Screen Orientation

Screen orientation information and locking.

**Package:** `@capacitor/screen-orientation`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/screen-orientation

## Installation

```bash
npm install @capacitor/screen-orientation@8
npx cap sync
```

This installs version 8, the version for Capacitor 8. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@7` for Capacitor 7 and `@6` for Capacitor 6. Without a version, npm installs version 9, which fails in a Capacitor 8 project.

## Configuration

### iOS

Optional. The lock only applies to the Capacitor View Controller. To also lock presented View Controllers, such as the one of the Browser plugin, add this method to `ios/App/App/AppDelegate.swift`:

```swift
func application(_ application: UIApplication, supportedInterfaceOrientationsFor window: UIWindow?) -> UIInterfaceOrientationMask {
  guard let bridgeViewController = window?.rootViewController as? CAPBridgeViewController else {
    return .all
  }
  return bridgeViewController.supportedInterfaceOrientations
}
```

If the file already has an older form of this method that reads `self.window!.rootViewController`, replace its body with the one above. Capacitor 8.5 and later use the UIScene lifecycle. There `self.window` of the `AppDelegate` is always `nil`, and the old form crashes on launch.

iPad only. An iPad allows Multitasking by default, and its orientation cannot be locked. To lock the orientation on an iPad, add to `ios/App/App/Info.plist`:

```xml
<key>UIRequiresFullScreen</key>
<true/>
```

### Android

With `targetSdk` 36, `lock()` has no effect on large screens (tablets) on Android 16 and higher. To opt out for now, add this inside `<application>` or `<activity>` in `android/app/src/main/AndroidManifest.xml`. The opt-out no longer works on Android 17.

```xml
<property android:name="android.window.PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY" android:value="true" />
```

## Usage

```typescript
import { ScreenOrientation } from '@capacitor/screen-orientation';

const { type } = await ScreenOrientation.orientation();
await ScreenOrientation.lock({ orientation: 'portrait' });
await ScreenOrientation.unlock();

ScreenOrientation.addListener('screenOrientationChange', (result) => {
  console.log('Orientation:', result.type);
});
```

## Notes

- `OrientationLockType`: 'any', 'natural', 'landscape', 'portrait', 'portrait-primary', 'portrait-secondary', 'landscape-primary', 'landscape-secondary'.
- With TypeScript 5.2+, import the `OrientationLockType` type from `@capacitor/screen-orientation`.

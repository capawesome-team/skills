# Upgrade 8 → 9: Capawesome plugins

This file lists the breaking changes of the Capawesome plugins between their version for Capacitor 8 and their version for Capacitor 9. Part 4 of the procedure in `upgrade-v8-to-v9-plugins.md` uses this file. Read only the blocks of the plugins that are in the app's `package.json`, and run every `grep` command from the project root.

## Contents

- [`@capawesome/capacitor-age-signals`](#capawesomecapacitor-age-signals)
- [`@capawesome/capacitor-alarm`](#capawesomecapacitor-alarm)
- [`@capawesome/capacitor-android-dark-mode-support`](#capawesomecapacitor-android-dark-mode-support)
- [`@capawesome/capacitor-android-sms-retriever`](#capawesomecapacitor-android-sms-retriever)
- [`@capawesome/capacitor-app-icon`](#capawesomecapacitor-app-icon)
- [`@capawesome/capacitor-app-integrity`](#capawesomecapacitor-app-integrity)
- [`@capawesome/capacitor-app-review`](#capawesomecapacitor-app-review)
- [`@capawesome/capacitor-app-shortcuts`](#capawesomecapacitor-app-shortcuts)
- [`@capawesome/capacitor-app-update`](#capawesomecapacitor-app-update)
- [`@capawesome/capacitor-badge`](#capawesomecapacitor-badge)
- [`@capawesome/capacitor-battery`](#capawesomecapacitor-battery)
- [`@capawesome/capacitor-clipboard`](#capawesomecapacitor-clipboard)
- [`@capawesome/capacitor-cloudinary`](#capawesomecapacitor-cloudinary)
- [`@capawesome/capacitor-compass`](#capawesomecapacitor-compass)
- [`@capawesome/capacitor-crisp`](#capawesomecapacitor-crisp)
- [`@capawesome/capacitor-dialog`](#capawesomecapacitor-dialog)
- [`@capawesome/capacitor-facebook-sign-in`](#capawesomecapacitor-facebook-sign-in)
- [`@capawesome/capacitor-ferrostar-navigation`](#capawesomecapacitor-ferrostar-navigation)
- [`@capawesome-team/capacitor-file-opener`](#capawesome-teamcapacitor-file-opener)
- [`@capawesome/capacitor-file-picker`](#capawesomecapacitor-file-picker)
- [`@capawesome/capacitor-flic`](#capawesomecapacitor-flic)
- [`@capawesome/capacitor-formbricks`](#capawesomecapacitor-formbricks)
- [`@capawesome/capacitor-google-play-services`](#capawesomecapacitor-google-play-services)
- [`@capawesome/capacitor-google-sign-in`](#capawesomecapacitor-google-sign-in)
- [`@capawesome/capacitor-grafana-faro`](#capawesomecapacitor-grafana-faro)
- [`@capawesome/capacitor-gyroscope`](#capawesomecapacitor-gyroscope)
- [`@capawesome/capacitor-haptics`](#capawesomecapacitor-haptics)
- [`@capawesome/capacitor-in-app-browser`](#capawesomecapacitor-in-app-browser)
- [`@capawesome/capacitor-install-referrer`](#capawesomecapacitor-install-referrer)
- [`@capawesome/capacitor-intercom`](#capawesomecapacitor-intercom)
- [`@capawesome/capacitor-intune`](#capawesomecapacitor-intune)
- [`@capawesome/capacitor-libsql`](#capawesomecapacitor-libsql)
- [`@capawesome/capacitor-light-sensor`](#capawesomecapacitor-light-sensor)
- [`@capawesome/capacitor-live-update`](#capawesomecapacitor-live-update)
- [`@capawesome/capacitor-managed-configurations`](#capawesomecapacitor-managed-configurations)
- [`@capawesome/capacitor-maplibre`](#capawesomecapacitor-maplibre)
- [`@capawesome/capacitor-passkeys`](#capawesomecapacitor-passkeys)
- [`@capawesome/capacitor-password-autofill`](#capawesomecapacitor-password-autofill)
- [`@capawesome/capacitor-pdf-annotator`](#capawesomecapacitor-pdf-annotator)
- [`@capawesome/capacitor-pdf-viewer`](#capawesomecapacitor-pdf-viewer)
- [`@capawesome/capacitor-photo-editor`](#capawesomecapacitor-photo-editor)
- [`@capawesome/capacitor-photo-manipulator`](#capawesomecapacitor-photo-manipulator)
- [`@capawesome/capacitor-pixlive`](#capawesomecapacitor-pixlive)
- [`@capawesome/capacitor-posthog`](#capawesomecapacitor-posthog)
- [`@capawesome/capacitor-proximity-sensor`](#capawesomecapacitor-proximity-sensor)
- [`@capawesome/capacitor-realtimekit`](#capawesomecapacitor-realtimekit)
- [`@capawesome/capacitor-root-detection`](#capawesomecapacitor-root-detection)
- [`@capawesome/capacitor-screen-orientation`](#capawesomecapacitor-screen-orientation)
- [`@capawesome/capacitor-singular`](#capawesomecapacitor-singular)
- [`@capawesome/capacitor-square-mobile-payments`](#capawesomecapacitor-square-mobile-payments)
- [`@capawesome/capacitor-superwall`](#capawesomecapacitor-superwall)
- [`@capawesome/capacitor-system-webview`](#capawesomecapacitor-system-webview)
- [`@capawesome/capacitor-tiktok-app-events`](#capawesomecapacitor-tiktok-app-events)
- [`@capawesome/capacitor-torch`](#capawesomecapacitor-torch)
- [`@capawesome/capacitor-volume`](#capawesomecapacitor-volume)
- [`@capawesome/capacitor-youtube-player`](#capawesomecapacitor-youtube-player)

## `@capawesome/capacitor-age-signals`

**Version:** `0.6` (Capacitor 8: `0.5`)

### Android Gradle variables

The plugin no longer reads `androidPlayAgeSignalsVersion` (`com.google.android.play:age-signals`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Error codes

On iOS, `getRegulatoryRequirements()`, `requestAgeRange(...)` and `showSignificantUpdateAcknowledgment(...)` now reject with `UNAVAILABLE` if the iOS version is too old for the called method. Before, they rejected with `NOT_SUPPORTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "NOT_SUPPORTED|NotSupported" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each hit. Change only the hits that handle an error of these three methods. The plugin still uses `NOT_SUPPORTED` for other cases, so keep the old check and add the new code:

```diff
-if (error.code === ErrorCode.NotSupported) {
+if (error.code === ErrorCode.NotSupported || error.code === 'UNAVAILABLE') {
```

## `@capawesome/capacitor-alarm`

**Version:** `0.2` (Capacitor 8: `0.1`)

### `isAvailable` on Web

On Web, the `isAvailable` method now resolves with `isAvailable: false`. Before, it rejected with `UNIMPLEMENTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "Alarm\.isAvailable\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the app catches the error of one of these calls to find out that the plugin is not available, read `isAvailable` from the result instead.

## `@capawesome/capacitor-android-dark-mode-support`

**Version:** `9` (Capacitor 8: `8`)

### Variables

On Android, the default of the `androidxWebkitVersion` variable is now `1.17.1`. If `android/variables.gradle` sets this variable, the app keeps its own value and does not get the new default. Tell the user if that value is lower than `1.17.1`.

## `@capawesome/capacitor-android-sms-retriever`

**Version:** `9` (Capacitor 8: `0.1`)

### Google Play services

On Android, the `com.google.android.gms:play-services-auth` library has been updated to version `22.0.0`. This version no longer contains the legacy Google Sign-In API. If another library in the app still uses this API, set version `21.6.0` of `com.google.android.gms:play-services-auth` with a constraint in `android/app/build.gradle`. "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md` shows the constraint.

### Android Gradle variables

The plugin no longer reads `playServicesAuthVersion` (`com.google.android.gms:play-services-auth`) and `playServicesAuthApiPhoneVersion` (`com.google.android.gms:play-services-auth-api-phone`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capawesome/capacitor-app-icon`

**Version:** `9` (Capacitor 8: `0.1`)

### `isAvailable` on Web

On Web, the `isAvailable` method now resolves with `isAvailable: false`. Before, it rejected with `UNIMPLEMENTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "AppIcon\.isAvailable\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the app catches the error of one of these calls to find out that the plugin is not available, read `isAvailable` from the result instead.

### `setIcon` and `resetIcon` on iOS

On iOS, the `setIcon` and `resetIcon` methods now reject with `UNAVAILABLE` if the system does not allow changing the app icon. Before, they rejected with `ICON_NOT_FOUND` or `CHANGE_FAILED` in this case. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "AppIcon\.(setIcon|resetIcon)\(|ICON_NOT_FOUND|CHANGE_FAILED|IconNotFound|ChangeFailed" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each hit. Change only the hits that handle an error of `AppIcon`, because other plugins can use the same names. Call `isAvailable` first or handle `UNAVAILABLE` at each of these hits. The plugin still uses `ICON_NOT_FOUND` and `CHANGE_FAILED` for other cases, so keep the old checks.

## `@capawesome/capacitor-app-integrity`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Android Gradle variables

The plugin no longer reads `playIntegrityVersion` (`com.google.android.play:integrity`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### `isAvailable` on Web

On Web, the `isAvailable` method now resolves with `isAvailable: false`. Before, it rejected with `UNIMPLEMENTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "AppIntegrity\.isAvailable\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the app catches the error of one of these calls to find out that the plugin is not available, read `isAvailable` from the result instead.

## `@capawesome/capacitor-app-review`

**Version:** `9` (Capacitor 8: `8`)

### Android Gradle variables

The plugin no longer reads `androidPlayReviewVersion` (`com.google.android.play:review`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Error codes

On iOS, the `openAppStore` method now rejects without a code if the App Store page could not be opened. Before, it resolved.

```bash
grep -rnE "AppReview\.openAppStore\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Make sure that the app handles the rejection at each hit.

## `@capawesome/capacitor-app-shortcuts`

**Version:** `9` (Capacitor 8: `8`)

### Shortcut handling on iOS

The plugin no longer receives the tapped shortcut through a notification. The `AppShortcutsPlugin.notificationName` and `AppShortcutsPlugin.userInfoShortcutItemKey` constants are removed. The app must call `AppShortcutsPlugin.handleShortcutItem(_:)` from both methods of `ios/App/App/SceneDelegate.swift` instead.

```bash
grep -rnE "AppShortcutsPlugin\.(notificationName|userInfoShortcutItemKey)" --include="*.swift" ios/App
```

Replace **every** hit in `ios/App/App/SceneDelegate.swift`:

```diff
-NotificationCenter.default.post(name: NSNotification.Name(AppShortcutsPlugin.notificationName), object: nil, userInfo: [AppShortcutsPlugin.userInfoShortcutItemKey: shortcutItem])
+AppShortcutsPlugin.handleShortcutItem(shortcutItem)
```

After the change, `ios/App/App/SceneDelegate.swift` must contain these parts. Keep all other code of the two methods as it is:

```swift
import AppShortcutsPlugin

class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
        if let shortcutItem = connectionOptions.shortcutItem {
            AppShortcutsPlugin.handleShortcutItem(shortcutItem)
        }
    }

    func windowScene(_ windowScene: UIWindowScene, performActionFor shortcutItem: UIApplicationShortcutItem, completionHandler: @escaping (Bool) -> Void) {
        AppShortcutsPlugin.handleShortcutItem(shortcutItem)
        completionHandler(true)
    }
}
```

**Do this check also if the search finds nothing.** The Capacitor 9 upgrade of the app empties the `SceneDelegate` class, and the old shortcut code can be gone with it. Run:

```bash
grep -n "handleShortcutItem" ios/App/App/SceneDelegate.swift
```

If the command prints nothing, add the import and the two methods of the block above to `ios/App/App/SceneDelegate.swift`. Without them, the `click` event no longer fires on iOS.

If a hit is in `ios/App/App/AppDelegate.swift`, remove the shortcut code there: the `if let shortcutItem` block in `application(_:didFinishLaunchingWithOptions:)` and the whole method `application(_:performActionFor:completionHandler:)`. Then add the two calls to `ios/App/App/SceneDelegate.swift` as shown above.

If `ios/App/Podfile` exists, the project uses CocoaPods. Then the import line is `import CapawesomeCapacitorAppShortcuts` rather than `import AppShortcutsPlugin`.

## `@capawesome/capacitor-app-update`

**Version:** `9` (Capacitor 8: `8`)

### Android Gradle variables

The plugin no longer reads `androidPlayAppUpdateVersion` (`com.google.android.play:app-update`) and `androidPlayServicesBaseVersion` (`com.google.android.gms:play-services-base`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Error codes

- On Android, the `getAppUpdateInfo` method now rejects with `UNAVAILABLE` if Google Play Services is missing, disabled or too old. Before, it rejected without a code.
- On iOS, the `openAppStore` method now rejects without a code if the App Store page could not be opened. Before, it resolved.
- On iOS, the `performImmediateUpdate`, `startFlexibleUpdate` and `completeFlexibleUpdate` methods now reject with `UNIMPLEMENTED`. Before, they rejected without a code.
- On Web, all methods now reject with `UNIMPLEMENTED`. Before, they rejected without a code.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "AppUpdate\.(getAppUpdateInfo|openAppStore|performImmediateUpdate|startFlexibleUpdate|completeFlexibleUpdate)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the app handles these errors, check for the codes named above at each hit. The rejection of `openAppStore` on iOS has no code, so make sure that the app handles it.

## `@capawesome/capacitor-badge`

**Version:** `9` (Capacitor 8: `8`)

### Android Gradle variables

The plugin no longer reads `shortcutBadgerVersion` (`me.leolin:ShortcutBadger`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Browsers without badges

On Web, all methods except `isAvailable` and `isSupported` now reject with `UNAVAILABLE` if the browser has no Badging API. Before, `set`, `increase` and `clear` failed there with a `TypeError`. `decrease` resolved, because the count was always 0 there. `get`, `checkPermissions` and `requestPermissions` resolved too. On Android and iOS, nothing changes. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "Badge\.(set|increase|decrease|clear|get|checkPermissions|requestPermissions)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the app is also served in a browser, call `isAvailable` first or catch `UNAVAILABLE` at each hit. Ask the user if the project does not show whether it is. If the app calls one of these methods with `await` and without a `catch`, the code after the call no longer runs in such a browser.

## `@capawesome/capacitor-battery`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Error code

On Web, the `getBatteryLevel` and `getBatteryState` methods now reject with `UNAVAILABLE` if the browser does not support the Battery Status API. Before, they rejected with `UNIMPLEMENTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "Battery\.(getBatteryLevel|getBatteryState)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the app checks for `UNIMPLEMENTED` on an error of one of these calls, check for `UNAVAILABLE` instead:

```diff
-if (error.code === 'UNIMPLEMENTED') {
+if (error.code === 'UNAVAILABLE') {
```

## `@capawesome/capacitor-clipboard`

**Version:** `9` (Capacitor 8: `0.1`)

### `error.data.code` removed

Errors that the plugin rejects on the Web no longer repeat the error code in `error.data.code`. Read the code from `error.code`, as on Android and iOS.

```bash
grep -rnE "data\??\.code" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each hit. Change only the hits that read the code of an error from this plugin:

```diff
-const code = error.data?.code;
+const code = error.code;
```

## `@capawesome/capacitor-cloudinary`

**Version:** `9` (Capacitor 8: `8`)

### Android Gradle variables

The plugin no longer reads `cloudinaryAndroidVersion` (`com.cloudinary:cloudinary-android`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capawesome/capacitor-compass`

**Version:** `0.2` (Capacitor 8: `0.1`)

### `isAvailable` on Web

On Web, the `isAvailable` method now resolves with `isAvailable: false`. Before, it rejected with `UNIMPLEMENTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "Compass\.isAvailable\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the app catches the error of one of these calls to find out that the plugin is not available, read `isAvailable` from the result instead.

## `@capawesome/capacitor-crisp`

**Version:** `0.2` (Capacitor 8: `0.1`)

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

### iOS Dependencies

The Crisp iOS SDK has been updated to version `3.1.2`. This version has a new chat interface, and the chatbox now supports audio and video calls that an operator starts. See the [release notes](https://github.com/crisp-im/crisp-sdk-ios/releases) of the Crisp iOS SDK.

The chat no longer starts if the `ios/App/App/Info.plist` file lacks the `NSCameraUsageDescription` or the `NSMicrophoneUsageDescription` key.

Do this check in every case. Here no hit means that a key is missing:

```bash
grep -nE "NSCameraUsageDescription|NSMicrophoneUsageDescription" ios/App/App/Info.plist
```

Add each key that the command does not find:

```diff
+<key>NSCameraUsageDescription</key>
+<string>The app needs access to your camera to send photos in the chat.</string>
+<key>NSMicrophoneUsageDescription</key>
+<string>The app needs access to your microphone to send voice messages in the chat.</string>
```

### `error.data.code` removed

Errors that the plugin rejects on the Web no longer repeat the error code in `error.data.code`. Read the code from `error.code`, as on Android and iOS.

```bash
grep -rnE "data\??\.code" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each hit. Change only the hits that read the code of an error from this plugin:

```diff
-const code = error.data?.code;
+const code = error.code;
```

### Android Gradle variables

The plugin no longer reads `crispSdkVersion` (`im.crisp:crisp-sdk`) and `firebaseMessagingVersion` (`com.google.firebase:firebase-messaging`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capawesome/capacitor-dialog`

**Version:** `0.3` (Capacitor 8: `0.2`)

### `error.data.code` removed

Errors that the plugin rejects on the Web no longer repeat the error code in `error.data.code`. Read the code from `error.code`, as on Android and iOS.

```bash
grep -rnE "data\??\.code" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each hit. Change only the hits that read the code of an error from this plugin:

```diff
-const code = error.data?.code;
+const code = error.code;
```

## `@capawesome/capacitor-facebook-sign-in`

**Version:** `0.2` (Capacitor 8: `0.1`)

### `error.data.code` removed

Errors that the plugin rejects on the Web no longer repeat the error code in `error.data.code`. Read the code from `error.code`, as on Android and iOS.

```bash
grep -rnE "data\??\.code" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each hit. Change only the hits that read the code of an error from this plugin:

```diff
-const code = error.data?.code;
+const code = error.code;
```

### Android Gradle variables

The plugin no longer reads `facebookLoginVersion` (`com.facebook.android:facebook-login`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### iOS Dependencies

The Facebook SDK is now limited to version `18.0.x` on iOS. Swift Package Manager and CocoaPods resolve version `18.0.3`. Versions `18.1.0` to `19.0.1` of the Facebook SDK can stop an app from starting on iOS versions before iOS 26 after an App Store update, see the [changelog](https://github.com/facebook/facebook-ios-sdk/blob/main/CHANGELOG.md) of the Facebook SDK. This changes two things for the app:

- The app goes back from version `18.1.x` to version `18.0.3` of the Facebook SDK and loses the changes and fixes of version `18.1`, for example Limited Login Refresh.
- If the app or another package needs a newer version of the Facebook SDK, the dependencies cannot be resolved.

Tell the user about both points.

## `@capawesome/capacitor-ferrostar-navigation`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Android Gradle variables

The plugin no longer reads `ferrostarVersion` (`com.stadiamaps.ferrostar:core`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

The `kotlin_version` variable is no longer used either, because the Android Gradle Plugin now compiles Kotlin itself. The plugin ignores the variable if the app still sets it.

## `@capawesome-team/capacitor-file-opener`

**Version:** `9` (Capacitor 8: `8`)

### Error codes

On Web, the `openFile` method now rejects with `OPEN_FAILED` if the browser does not open the new window, for example because of a popup blocker. Before, it resolved.

```bash
grep -rnE "FileOpener\.openFile\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the app runs on the Web, make sure that each hit runs in a user gesture, such as a click, and that the app handles `OPEN_FAILED`.

## `@capawesome/capacitor-file-picker`

**Version:** `9` (Capacitor 8: `8`)

### Error codes

On iOS, the `checkPermissions` and `requestPermissions` methods now reject with `UNIMPLEMENTED`. Before, the promise of these calls never settled. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "FilePicker\.(checkPermissions|requestPermissions)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Make sure that each hit runs only on Android.

## `@capawesome/capacitor-flic`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Android Gradle variables

The plugin no longer reads `flic2libVersion` (`com.github.50ButtonsEach:flic2lib-android`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capawesome/capacitor-formbricks`

**Version:** `0.2` (Capacitor 8: `0.1`)

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

If the folder `ios` exists, the plugin needs version `9.1.1` or later of the Capacitor CLI (`@capacitor/cli`). Older versions cannot resolve the Formbricks iOS SDK. Read the installed version with `npm ls @capacitor/cli`. If it is lower than `9.1.1`, tell the user that the Capacitor packages of the project must be updated first, and ask before the update.

### Android Gradle variables

The plugin no longer reads `formbricksAndroidVersion` (`com.formbricks:android`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

The `kotlin_version` variable is no longer used either, because the Android Gradle Plugin now compiles Kotlin itself. The plugin ignores the variable if the app still sets it.

### `environmentId` option

The `environmentId` option of the `setup(...)` method has been renamed to `workspaceId`, because the Formbricks SDKs now use this name. Pass the same ID as before.

```bash
grep -rnE "environmentId" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Change **every** hit that is an option of `Formbricks.setup(...)`:

```diff
 await Formbricks.setup({
   appUrl: 'https://app.formbricks.com',
-  environmentId: 'YOUR_ENVIRONMENT_ID',
+  workspaceId: 'YOUR_ENVIRONMENT_ID',
 });
```

### Formbricks JS SDK

On the Web, the plugin now requires version 5 of the `@formbricks/js` package. Check the installed version:

```bash
grep -n '"@formbricks/js"' package.json
```

If the version is lower than 5, update the package:

```bash
npm install @formbricks/js@5
```

If the user hosts Formbricks themselves, their instance must run Formbricks 5.0.0 or later. Tell the user.

## `@capawesome/capacitor-google-play-services`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Android Gradle variables

The plugin no longer reads `androidPlayServicesBaseVersion` (`com.google.android.gms:play-services-base`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### `isAvailable` on iOS and Web

On iOS and Web, the `isAvailable` method now resolves with `isAvailable: false`. Before, it rejected with `UNIMPLEMENTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "GooglePlayServices\.isAvailable\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the app catches the error of one of these calls to find out that the plugin is not available, read `isAvailable` from the result instead.

`Capacitor.isPluginAvailable('GooglePlayServices')` now returns `true` on iOS and Web. If the app uses it to find out whether the plugin works, check the platform with `Capacitor.getPlatform()` instead.

```bash
grep -rnE "isPluginAvailable\(['\"]GooglePlayServices['\"]\)" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
-if (Capacitor.isPluginAvailable('GooglePlayServices')) {
+if (Capacitor.getPlatform() === 'android') {
```

## `@capawesome/capacitor-google-sign-in`

**Version:** `9` (Capacitor 8: `0.1`)

### Error codes

On **Android**, `signIn(...)` now rejects with `SIGN_IN_CANCELED` only if the user canceled the sign-in flow. Google Play services also reports failures such as `[16] Account reauth failed.` (e.g. caused by a wrong SHA-1 fingerprint) as a cancellation. These failures now reject without an error code and keep the original error message. The error message of a user cancellation is now always `The user canceled the sign-in flow.`, as on iOS.

```bash
grep -rnE "GoogleSignIn\.signIn\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Make sure that the app handles an error without a code at each hit. Such an error is a failure, not a cancellation.

### Parallel calls

On **Android** and **iOS**, a `signIn(...)` call that is made while another `signIn(...)` or `authorize(...)` call is still running now rejects. Before, it started a second sign-in flow. Make sure that the app does not call `signIn(...)` again before the first call has settled.

### Android Gradle variables

The plugin no longer reads `googleIdVersion` (`com.google.android.libraries.identity.googleid:googleid`) and `playServicesAuthVersion` (`com.google.android.gms:play-services-auth`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Variables

On Android, the default of the `androidxCredentialsVersion` variable is now `1.6.0`. If `android/variables.gradle` sets this variable, the app keeps its own value and does not get the new default. Tell the user if that value is lower than `1.6.0`.

### Android Dependencies

The plugin now uses version `22.0.0` of `com.google.android.gms:play-services-auth` and version `1.2.1` of `com.google.android.libraries.identity.googleid:googleid`. See the [release notes](https://developers.google.com/android/guides/releases) of Google Play services.

Version `22.0.0` of `play-services-auth` no longer contains the legacy Google Sign-In API. If another library in the app still uses this API, set version `21.6.0` of `com.google.android.gms:play-services-auth` with a constraint in `android/app/build.gradle`. "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md` shows the constraint.

On Android, the `email` property in the result of `signIn(...)` can now be `null` if the ID token contains no email address. Before, it was always a string on Android. Make sure that the app handles `email: null`.

### iOS Dependencies

The Google Sign-In SDK has been updated to version `10.1.0`. It uses AppAuth 3 and GTMAppAuth 6. If another package in the app needs an older major version of AppAuth or GTMAppAuth, the dependencies cannot be resolved. See the [release notes](https://github.com/google/GoogleSignIn-iOS/releases) of the Google Sign-In SDK.

## `@capawesome/capacitor-grafana-faro`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Android Gradle variables

The plugin no longer reads `okhttp3Version` (`com.squareup.okhttp3:okhttp`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capawesome/capacitor-gyroscope`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Devices without a gyroscope

On Android and iOS, all methods except `isAvailable` now reject with `UNAVAILABLE` on a device without a gyroscope. Before, `checkPermissions` and `requestPermissions` resolved with `granted`, `stopMeasurementUpdates` resolved on Android, and the other methods rejected without a code. On Web, `checkPermissions` and `requestPermissions` now reject with `UNAVAILABLE` instead of a `TypeError` in a browser without the Gyroscope API. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "Gyroscope\.[a-zA-Z]+\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Call `isAvailable` first or handle `UNAVAILABLE` at each hit that is not a call of `isAvailable`.

## `@capawesome/capacitor-haptics`

**Version:** `0.3` (Capacitor 8: `0.2`)

### Devices without haptic feedback

On Android and iOS, the `impact`, `notification`, `playPattern`, `selectionChanged`, `selectionEnd`, `selectionStart` and `vibrate` methods now reject with `UNAVAILABLE` on a device without haptic feedback. On Android, the same applies to `performAndroidHapticFeedback`. Before, these methods resolved without effect, except `playPattern` on iOS. On iOS, this affects every iPad, because iPads have no haptic hardware. On Android, it affects devices without a vibrator, which is common for tablets. `playAndroidComposition` already rejected with `UNAVAILABLE` on Android before. On Web, `selectionChanged`, `selectionEnd` and `selectionStart` now also reject with `UNAVAILABLE` in a browser without the Vibration API, as `impact`, `notification`, `playPattern` and `vibrate` already did. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

On such a device, a call without a `catch` now ends in an unhandled error. With `await`, the code after the call no longer runs.

```bash
grep -rnE "Haptics\.(impact|notification|playPattern|selectionChanged|selectionEnd|selectionStart|vibrate|performAndroidHapticFeedback)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each hit. Another plugin can export an object with the same name, so change only the files that import `Haptics` from `@capawesome/capacitor-haptics`. Call `isAvailable()` once and skip the haptics calls if it resolves with `isAvailable: false`, or catch `UNAVAILABLE` at each hit.

## `@capawesome/capacitor-in-app-browser`

**Version:** `0.3` (Capacitor 8: `0.2`)

### Option names

The options of the `openInSystemBrowser(...)` and `openInWebView(...)` methods have new names. The `android` and `ios` objects have been removed. All options are now set directly on the options object:

| Method                | Before                                             | After                                   |
| --------------------- | -------------------------------------------------- | --------------------------------------- |
| `openInSystemBrowser` | `android.hideToolbarOnScroll`, `ios.barCollapsing` | `hideToolbarOnScroll`                   |
| `openInSystemBrowser` | `android.showTitle`                                | `showTitle`                             |
| `openInSystemBrowser` | `android.toolbarColor`, `ios.toolbarColor`         | `toolbarBackgroundColor`                |
| `openInSystemBrowser` | `ios.dismissButtonStyle`                           | `iosDismissButtonStyle`                 |
| `openInSystemBrowser` | `ios.readerMode`                                   | `enterReaderMode`                       |
| `openInWebView`       | `android.allowZoom`                                | `allowZoom`                             |
| `openInWebView`       | `android.hardwareBackButton`                       | `androidGoBackOnBackPress`              |
| `openInWebView`       | `android.pauseMediaWhenHidden`                     | `pauseMediaInBackground`                |
| `openInWebView`       | `ios.allowsBackForwardNavigationGestures`          | `iosAllowBackForwardNavigationGestures` |
| `openInWebView`       | `ios.overscroll`                                   | `allowOverscroll`                       |
| `openInWebView`       | `dataStore`                                        | `dataStoreMode`                         |
| `openInWebView`       | `mediaPlaybackRequiresUserAction`                  | `requireUserActionForMediaPlayback`     |
| `openInWebView`       | `visible`                                          | `preload`                               |
| `openInWebView`       | `toolbar.color`                                    | `toolbar.textColor`                     |
| `openInWebView`       | `toolbar.visible`                                  | `toolbar.show`                          |

Some options also changed their meaning, default or values:

- The `preload` option has the opposite meaning of the `visible` option. Replace `visible: false` with `preload: true`.
- The `hideToolbarOnScroll` option is `false` by default on both platforms. On iOS, the toolbar collapsed by default before. Set `hideToolbarOnScroll: true` to keep this behavior.
- The `hideToolbarOnScroll` and `toolbarBackgroundColor` options now apply to both platforms. If the app used a different value per platform, choose the value with `Capacitor.getPlatform()`.
- The `iosDismissButtonStyle` and `dataStoreMode` options now take the `IosDismissButtonStyle` and `DataStoreMode` enums, which the plugin exports. Their values are upper case. Replace `'cancel'`, `'close'` and `'done'` with `IosDismissButtonStyle.Cancel`, `IosDismissButtonStyle.Close` and `IosDismissButtonStyle.Done`. Replace `'isolated'` and `'shared'` with `DataStoreMode.Isolated` and `DataStoreMode.Shared`.

An old option name or an old lower case value is ignored without an error. Find every call:

```bash
grep -rnE "openInSystemBrowser|openInWebView" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Read the options object of **every** hit and apply the table and the list above:

```diff
+import { DataStoreMode } from '@capawesome/capacitor-in-app-browser';
+
 await InAppBrowser.openInWebView({
   url: 'https://capawesome.io',
-  dataStore: 'isolated',
-  ios: {
-    overscroll: false,
-  },
+  allowOverscroll: false,
+  dataStoreMode: DataStoreMode.Isolated,
+  preload: true,
   toolbar: {
-    color: '#FFFFFF',
+    textColor: '#FFFFFF',
   },
-  visible: false,
 });
```

The `OpenInSystemBrowserAndroidOptions`, `OpenInSystemBrowserIosOptions`, `OpenInWebViewAndroidOptions` and `OpenInWebViewIosOptions` interfaces and the `DismissButtonStyle` and `WebViewDataStore` types have been removed.

```bash
grep -rnwE "OpenInSystemBrowserAndroidOptions|OpenInSystemBrowserIosOptions|OpenInWebViewAndroidOptions|OpenInWebViewIosOptions|DismissButtonStyle|WebViewDataStore" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

The options of the four interfaces are now part of `OpenInSystemBrowserOptions` and `OpenInWebViewOptions`. Replace the two types with the enums:

```diff
-const style: DismissButtonStyle = 'close';
-const dataStore: WebViewDataStore = 'isolated';
+const style: IosDismissButtonStyle = IosDismissButtonStyle.Close;
+const dataStore: DataStoreMode = DataStoreMode.Isolated;
```

## `@capawesome/capacitor-install-referrer`

**Version:** `9` (Capacitor 8: `0.1`)

### Android Gradle variables

The plugin no longer reads `installReferrerVersion` (`com.android.installreferrer:installreferrer`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capawesome/capacitor-intercom`

**Version:** `0.2` (Capacitor 8: `0.1`)

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

### `error.data.code` removed

Errors that the plugin rejects on the Web no longer repeat the error code in `error.data.code`. Read the code from `error.code`, as on Android and iOS.

```bash
grep -rnE "data\??\.code" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each hit. Change only the hits that read the code of an error from this plugin:

```diff
-const code = error.data?.code;
+const code = error.code;
```

### Android Gradle variables

The plugin no longer reads `intercomSdkVersion` (`io.intercom.android:intercom-sdk-base`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capawesome/capacitor-intune`

**Version:** `0.2` (Capacitor 8: `0.1`)

### iOS 18

The Microsoft Intune App SDK for iOS has been updated to version 22, which requires iOS 18 and Xcode 27. The deployment target of the app must be **18.0** or later. Apply these steps:

1. In `ios/App/App.xcodeproj/project.pbxproj`, replace **all** `IPHONEOS_DEPLOYMENT_TARGET` values that are lower than `18.0`:

   ```diff
   -IPHONEOS_DEPLOYMENT_TARGET = 16.0;
   +IPHONEOS_DEPLOYMENT_TARGET = 18.0;
   ```

2. If `ios/App/Podfile` exists, the project uses CocoaPods. Set the platform in `ios/App/Podfile`:

   ```diff
   -platform :ios, '16.0'
   +platform :ios, '18.0'
   ```

3. If `ios/App/Podfile` does not exist, the project uses Swift Package Manager. Set `experimental.ios.spm.swiftToolsVersion` to `6.0` or higher in the Capacitor configuration file (`capacitor.config.ts` or `capacitor.config.json`):

   ```json
   {
     "experimental": {
       "ios": {
         "spm": {
           "swiftToolsVersion": "6.0"
         }
       }
     }
   }
   ```

   Each iOS version needs a minimum Swift tools version: iOS 18 needs `6.0`, iOS 26 needs `6.2` and iOS 27 needs `6.4`. This option is experimental in Capacitor. It only changes the `ios/App/CapApp-SPM/Package.swift` file that the Capacitor CLI generates for the app, not any plugin. Do not edit that file by hand.

4. Step 5 of `SKILL.md` runs `npx cap sync`, which applies the change.

### Android Gradle variables

The plugin no longer reads `intuneMamSdkVersion` (`com.microsoft.intune.mam:Microsoft.Intune.MAM.SDK`) and `msalVersion` (`com.microsoft.identity.client:msal`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capawesome/capacitor-libsql`

**Version:** `0.3` (Capacitor 8: `0.2`)

### Android Gradle variables

The plugin no longer reads `libsqlVersion` (`tech.turso.libsql:libsql`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

The `kotlin_version` variable is no longer used either, because the Android Gradle Plugin now compiles Kotlin itself. The plugin ignores the variable if the app still sets it.

### `transactionId` option

The `transactionId` option of `execute(...)` and `query(...)` was removed. The option never had an effect: every statement that runs on a connection with an open transaction is part of that transaction. `commitTransaction(...)` and `rollbackTransaction(...)` still need the `transactionId`.

```bash
grep -rnE "transactionId" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each hit. Remove the option from every object that is passed to `Libsql.execute(...)` or `Libsql.query(...)`. Keep it in every other call:

```diff
 await Libsql.execute({
   connectionId: 'my-connection-id',
   statement: 'UPDATE my_table SET column1 = ? WHERE column2 = ?',
   values: ['new_value', 'value2'],
-  transactionId,
 });
 await Libsql.commitTransaction({
   connectionId: 'my-connection-id',
   transactionId,
 });
```

## `@capawesome/capacitor-light-sensor`

**Version:** `0.2` (Capacitor 8: `0.1`)

### `isAvailable` on iOS and Web

On iOS and Web, the `isAvailable` method now resolves with `isAvailable: false`. Before, it rejected with `UNIMPLEMENTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "LightSensor\.isAvailable\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the app catches the error of one of these calls to find out that the plugin is not available, read `isAvailable` from the result instead.

## `@capawesome/capacitor-live-update`

**Version:** `9` (Capacitor 8: `8`)

### Android Gradle variables

The plugin no longer reads these variables. See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

- `okhttp3Version` (`com.squareup.okhttp3:okhttp`, `com.squareup.okhttp3:okhttp-brotli`)
- `zip4jVersion` (`net.lingala.zip4j:zip4j`)
- `ionicLiveUpdateProviderVersion` (`io.ionic:liveupdateprovider`)
- `kotlinxCoroutinesVersion` (`org.jetbrains.kotlinx:kotlinx-coroutines-android`). The plugin no longer uses this library, so it needs no constraint. Other plugins read this variable too, for example `@capacitor/geolocation`.

A constraint for another OkHttp version must name both libraries of `okhttp3Version`.

The `kotlin_version` variable is no longer used either, because the Android Gradle Plugin now compiles Kotlin itself. The plugin ignores the variable if the app still sets it.

### `fetchLatestBundle()` method

The `fetchLatestBundle()` method now returns `artifactType`, `checksum`, `downloadUrl` and `signature` only for self-hosted bundles. For a bundle that is hosted on Capawesome Cloud, these properties are no longer set.

If the app checks `downloadUrl` before it downloads a bundle from Capawesome Cloud, it now skips the download without an error. If it passes `downloadUrl` without a check, `downloadBundle()` now rejects. If the bundles are self-hosted, nothing changes. The `sync()` method is not affected.

```bash
grep -rnE "fetchLatestBundle|downloadUrl" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the app downloads bundles from Capawesome Cloud with `fetchLatestBundle()` and `downloadBundle()`, use the new `downloadLatestBundle()` method at **every** such place. It downloads and verifies the latest bundle without setting it as the next bundle:

```diff
-const result = await LiveUpdate.fetchLatestBundle({ channel: 'production' });
-if (result.bundleId && result.downloadUrl) {
-  await LiveUpdate.downloadBundle({
-    artifactType: result.artifactType,
-    bundleId: result.bundleId,
-    url: result.downloadUrl,
-  });
-  await LiveUpdate.setNextBundle({ bundleId: result.bundleId });
-}
+const result = await LiveUpdate.downloadLatestBundle({ channel: 'production' });
+if (result.bundleId) {
+  await LiveUpdate.setNextBundle({ bundleId: result.bundleId });
+}
```

The `downloadLatestBundle()` method follows the rules of `sync()`, not the rules of `downloadBundle()`:

- It rejects with `SYNC_IN_PROGRESS` while a sync is in progress.
- It returns no bundle if the latest bundle is blocked or the app already runs it.
- It returns the bundle without a new download if the bundle is already on the device. It does not reject with `BUNDLE_ALREADY_EXISTS`.

The app can still call `fetchLatestBundle()` first to check whether a new bundle is available.

### Ionic Live Update Provider SDK integration

This entry only applies if the app uses the plugin as the live update provider of **Ionic Portals** or **Federated Capacitor**. Check:

```bash
grep -rnE "LiveUpdateIonicManager|IonicProvider|liveUpdateConfig" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.json" --include="*.swift" --include="*.kt" --include="*.java" --include="Podfile" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=Pods .
```

A hit for `liveUpdateConfig` counts only if its `pluginName` is `'LiveUpdate'`. No hit means the app does not use the integration. Skip this entry.

The public API of `LiveUpdateIonicManager` is unchanged, so the code still compiles. The following behavior is different. Tell the user about each point that fits the app:

- **Own bundle storage:** A manager now stores its bundles in its own folder, separate from the bundles of the JavaScript API. After the update of the plugin, each manager serves the seed content once and downloads its bundle again with the next `sync()`. The bundles that an older version of the plugin stored for the manager are deleted.
- **JavaScript API:** `getBundles()`, `getDownloadedBundles()`, `deleteBundle()` and `ready()` with `autoDeleteBundles` no longer reach the bundles of a manager.
- **State per app ID:** The state of a manager is now scoped by its app ID only, no longer by its app ID and channel. Managers with the same app ID share one bundle, so an app ID can use only one channel at a time. If one of these managers has already synced a bundle, `sync()` of the others returns no update for it, and `latestAppDirectory` returns the new bundle for all of them.
- **Native app update:** A manager now forgets its synced bundle when the version code or the version name of the native app changes, on both platforms. Before, only a new version code (`CFBundleVersion` on iOS) had this effect. Set the new configuration key `versionName` or `versionCode` if a manager should keep its bundle across updates of the native app. The update check then sends this value in place of the value of the native app.
- **Configuration keys:** Under Federated Capacitor, the keys `publicKey`, `serverDomain` and `httpTimeout` of the manager configuration are no longer ignored. A key with the wrong type now fails the manager construction there too. A key that is not set falls back to the configuration of the plugin as before.
- **Download progress:** Under Federated Capacitor, the download of a manager no longer sends `downloadBundleProgress` events to the JavaScript API.
- **App ID:** The manager construction now fails with `appId must be a UUID.` if the app ID is not a UUID.
- **Manager that the app constructs itself:** A manager that is constructed without `createManager(...)` no longer uses the values set via `setConfig()` and `setChannel()`. Set `appId` in the manager configuration. Without `channel`, the manager still uses the native channel configuration.

On Android, the constructor `LiveUpdate(LiveUpdateConfig, Context)` was removed. Search the native code:

```bash
grep -rnw "LiveUpdate" android --include="*.java" --include="*.kt" --exclude-dir=build
```

If a hit constructs `LiveUpdate` itself, the code no longer compiles. Use the native `LiveUpdateApp` class to update a web app without the plugin. Read the [native API guide](https://github.com/capawesome-team/capacitor-plugins/blob/main/packages/live-update/docs/native-api.md) and show the change to the user before applying it.

A native Ionic Portals host is not a Capacitor project, so the Capacitor upgrade does not raise its versions. The [setup guide](https://github.com/capawesome-team/capacitor-plugins/blob/main/packages/live-update/docs/ionic-live-update-provider-sdk-integration.md) names what such a host needs: Ionic Portals `0.15.0` or later, version 9 of this plugin in its `package.json`, version 9 of `@capacitor/android` in an Android host, `minSdkVersion` 26 or higher on Android and iOS 16 or later.

## `@capawesome/capacitor-managed-configurations`

**Version:** `9` (Capacitor 8: `8`)

### Error codes

On Web, the `getString`, `getNumber` and `getBoolean` methods now reject with `UNIMPLEMENTED`. Before, they rejected without a code. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "ManagedConfigurations\.(getString|getNumber|getBoolean)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the app handles this error, check for `UNIMPLEMENTED` at each hit.

## `@capawesome/capacitor-maplibre`

**Version:** `0.3` (Capacitor 8: `0.2`)

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

### `error.data.code` removed

Errors no longer repeat the error code in `error.data.code`. This applies to the Web and to `createMap(...)` on Android and iOS. Read the code from `error.code`.

```bash
grep -rnE "data\??\.code" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each hit. Change only the hits that read the code of an error from this plugin:

```diff
-const code = error.data?.code;
+const code = error.code;
```

### Android Gradle variables

The plugin no longer reads `mapLibreVersion` (`org.maplibre.gl:android-sdk-vulkan-opengl`) and `mapLibreAnnotationVersion` (`org.maplibre.gl:android-plugin-annotation`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Error code

On Web, the `setFrame` method now rejects with `UNIMPLEMENTED`. Before, it rejected with `UNAVAILABLE`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "MapLibre\.setFrame\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the app checks for `UNAVAILABLE` on an error of one of these calls, check for `UNIMPLEMENTED` instead:

```diff
-if (error.code === 'UNAVAILABLE') {
+if (error.code === 'UNIMPLEMENTED') {
```

## `@capawesome/capacitor-passkeys`

**Version:** `9` (Capacitor 8: `0.1`)

### Variables

On Android, the default of the `androidxCredentialsVersion` variable is now `1.6.0`. If `android/variables.gradle` sets this variable, the app keeps its own value and does not get the new default. Tell the user if that value is lower than `1.6.0`.

### `error.data.code` removed

Errors that the plugin rejects on the Web no longer repeat the error code in `error.data.code`. Read the code from `error.code`, as on Android and iOS.

```bash
grep -rnE "data\??\.code" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each hit. Change only the hits that read the code of an error from this plugin:

```diff
-const code = error.data?.code;
+const code = error.code;
```

### Error codes

- On Android, the `createPasskey` and `getPasskey` methods now reject with `UNAVAILABLE` if the device runs Android 8.1 or lower.
- On Web, the `createPasskey` and `getPasskey` methods now reject with `UNAVAILABLE` if the browser does not support WebAuthn. Before, they rejected with `NOT_SUPPORTED`.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "NOT_SUPPORTED|NotSupported" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each hit. Change only the hits that handle an error of these two methods. The plugin still uses `NOT_SUPPORTED` for other cases, so keep the old check and add the new code:

```diff
-if (error.code === ErrorCode.NotSupported) {
+if (error.code === ErrorCode.NotSupported || error.code === 'UNAVAILABLE') {
```

## `@capawesome/capacitor-password-autofill`

**Version:** `9` (Capacitor 8: `0.1`)

### Variables

On Android, the default of the `androidxCredentialsVersion` variable is now `1.6.0`. If `android/variables.gradle` sets this variable, the app keeps its own value and does not get the new default. Tell the user if that value is lower than `1.6.0`.

## `@capawesome/capacitor-pdf-annotator`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Android Gradle variables

The `kotlin_version` variable is no longer used, because the Android Gradle Plugin now compiles Kotlin itself. The plugin ignores the variable if the app still sets it.

### Error codes

On Android, the `open` method now rejects with `UNAVAILABLE` if the device does not support PDF annotations. Before, it rejected with `NOT_SUPPORTED`. The `NOT_SUPPORTED` value has been removed from the `ErrorCode` enum. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "NOT_SUPPORTED|NotSupported" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each hit. Change **every** hit that handles an error of this plugin:

```diff
-if (error.code === ErrorCode.NotSupported) {
+if (error.code === 'UNAVAILABLE') {
```

## `@capawesome/capacitor-pdf-viewer`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Android Gradle variables

The plugin no longer reads `androidPdfViewerVersion` (`io.github.oothp:android-pdf-viewer`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capawesome/capacitor-photo-editor`

**Version:** `9` (Capacitor 8: `8`)

### Errors of `editPhoto`

On iOS and Web, the `editPhoto` method now rejects with `UNIMPLEMENTED`. Before, it rejected with an error without a code. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "PhotoEditor\.editPhoto\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the app catches errors of this method, handle `UNIMPLEMENTED` at each hit.

## `@capawesome/capacitor-photo-manipulator`

**Version:** `9` (Capacitor 8: `0.1`)

### `error.data.code` removed

Errors that the plugin rejects on the Web no longer repeat the error code in `error.data.code`. Read the code from `error.code`, as on Android and iOS.

```bash
grep -rnE "data\??\.code" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each hit. Change only the hits that read the code of an error from this plugin:

```diff
-const code = error.data?.code;
+const code = error.code;
```

## `@capawesome/capacitor-pixlive`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Variables

On Android, the default of the `androidxMediaVersion` variable is now `1.8.0`. If `android/variables.gradle` sets this variable, the app keeps its own value and does not get the new default. Tell the user if that value is lower than `1.8.0`.

## `@capawesome/capacitor-posthog`

**Version:** `9` (Capacitor 8: `8`)

### Android variables

The plugin no longer reads `posthogVersion` (`com.posthog:posthog-android`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`. A constraint for this library must set another 4.x version.

The `kotlin_version` variable is no longer used either, because the Android Gradle Plugin now compiles Kotlin itself. The plugin ignores the variable if the app still sets it.

The `androidxCoreKtxVersion` variable is replaced by `androidxCoreVersion`, because the plugin now depends on `androidx.core:core` and no longer on `androidx.core:core-ktx`.

```bash
grep -n "androidxCoreKtxVersion" android/variables.gradle
```

If there is a hit, check first whether the file already sets the new variable:

```bash
grep -n "androidxCoreVersion" android/variables.gradle
```

- This command prints a line: this is the normal case, because the Capacitor template sets `androidxCoreVersion`. Do not add a second line. Tell the user that the plugin now uses the value of `androidxCoreVersion`, and remove the `androidxCoreKtxVersion` line unless something else in the app still uses it.
- This command prints nothing: rename the variable and keep its value:

  ```diff
  -androidxCoreKtxVersion = '<version>'
  +androidxCoreVersion = '<version>'
  ```

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

### PostHog SDK 4

The plugin now uses version 4 of the PostHog Android SDK and the PostHog iOS SDK. This changes the following behavior on Android and iOS. Tell the user about each point that fits the app:

- Events are now sent to the `/i/v1/analytics/events` path, with the project token in an `Authorization: Bearer <token>` header. If `apiHost` points to the user's own reverse proxy or to a self-hosted PostHog instance, it must serve this path. It must pass the `Authorization` header and all `PostHog-*` headers through unchanged. Proxies set up from the PostHog proxy guides before October 29, 2026 must be updated. The PostHog managed reverse proxy needs no change.
- `getFeatureFlagPayload(...)` now returns `null` for a payload that is not valid JSON, such as plain text saved as `hello`. Such payloads must be saved as valid JSON in PostHog.
- On iOS, `isFeatureEnabled(...)` now returns `false` for a feature flag whose variant is an empty string, as on Android. Such variants must be renamed in PostHog.
- Session replay now always records screenshots. Before, it recorded wireframes unless `screenshotMode` was enabled, and the web view of the app was only a placeholder. Now the web view is masked as a whole while `maskAllTextInputs` or `maskAllImages` is enabled, which is the default. If both options are disabled, the web view is recorded with its full content. The recordings must be checked after the update.
- PostHog now drops events with a distinct ID longer than 200 bytes. A long ID that identifies a user must be shortened or hashed.
- The `$locale` property now holds the first preferred language of the device with its region, such as `de-CH`. The new `$app_language` property holds the language that the app shows, where the platform reports it. Insights and cohorts that filter on `$locale` must be updated.
- On iOS, an event property with a `null` value is no longer sent.

See the migration guides of the [Android SDK](https://github.com/PostHog/posthog-android/blob/main/MIGRATION.md) and the [iOS SDK](https://github.com/PostHog/posthog-ios/blob/main/MIGRATION.md) for all changes.

### `screenshotMode` property

The `screenshotMode` property of the `SessionReplayOptions` interface has been removed, because session replay now always records masked screenshots.

```bash
grep -rnE "screenshotMode" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --include="capacitor.config.json" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Remove **every** hit from the `setup(...)` options and from `sessionReplayConfig` in the Capacitor configuration file:

```diff
 await Posthog.setup({
   apiKey: 'YOUR_API_KEY',
   enableSessionReplay: true,
   sessionReplayConfig: {
-    screenshotMode: true,
     maskAllTextInputs: true,
   },
 });
```

### `register(...)` method

The `register(...)` method now rejects with the message `value must be provided.` on all platforms if the `value` is `null` or missing. Before, iOS registered a `null` value, and the Web registered a `null` or missing value.

```bash
grep -rnE "Posthog\.register\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each hit. If the value can be `null` or `undefined`, call the `unregister(...)` method in that case. It removes the super property:

```diff
-await Posthog.register({ key: 'plan', value: plan });
+if (plan === null || plan === undefined) {
+  await Posthog.unregister({ key: 'plan' });
+} else {
+  await Posthog.register({ key: 'plan', value: plan });
+}
```

## `@capawesome/capacitor-proximity-sensor`

**Version:** `0.2` (Capacitor 8: `0.1`)

### `isAvailable` on Web

On Web, the `isAvailable` method now resolves with `isAvailable: false`. Before, it rejected with `UNIMPLEMENTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "ProximitySensor\.isAvailable\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the app catches the error of one of these calls to find out that the plugin is not available, read `isAvailable` from the result instead.

## `@capawesome/capacitor-realtimekit`

**Version:** `0.3` (Capacitor 8: `0.2`)

### Android Gradle variables

The plugin no longer reads `realtimekitUiVersion` (`com.cloudflare.realtimekit:ui-android`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### RealtimeKit SDKs 3

The RealtimeKit SDKs have been updated to version 3 on Android and iOS. This changes the following for the app. Tell the user about each point:

- The SDKs no longer support Dyte. Meetings and participant tokens that still use Dyte no longer work. They must be moved to Cloudflare RealtimeKit.
- The server no longer provides meeting plugins such as the whiteboard, and this plugin does not declare any. They are no longer available in the meeting.
- Since SDK version 3.1.0, the SDK asks for the microphone or camera permission when a user unmutes audio or video in a meeting that was started with `enableAudio` or `enableVideo` set to `false`. Before, the button was disabled in this case.
- On iOS, the SDKs moved to the repositories [`cloudflare/realtimekit-ios-core`](https://github.com/cloudflare/realtimekit-ios-core) and [`cloudflare/realtimekit-ios-ui`](https://github.com/cloudflare/realtimekit-ios-ui).

Check whether the Xcode project adds one of the old `dyte-in` packages itself:

```bash
grep -n "dyte-in" ios/App/App.xcodeproj/project.pbxproj
```

If there is a hit, replace the old repository with the new one:

```diff
-repositoryURL = "https://github.com/dyte-in/RealtimeKitCoreiOS.git";
+repositoryURL = "https://github.com/cloudflare/realtimekit-ios-core.git";
-repositoryURL = "https://github.com/dyte-in/RealtimeKitUI.git";
+repositoryURL = "https://github.com/cloudflare/realtimekit-ios-ui.git";
```

Each of the two package references also has a `requirement` block right below its `repositoryURL` line. Set the version in both blocks to `3.3.0`. The plugin needs exactly this version, so a reference that stays on an older version cannot be resolved.

## `@capawesome/capacitor-root-detection`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Android Gradle variables

The plugin no longer reads `rootbeerVersion` (`com.scottyab:rootbeer-lib`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capawesome/capacitor-screen-orientation`

**Version:** `9` (Capacitor 8: `8`)

### `lock` and `unlock` on Web

On Web, the `lock` and `unlock` methods now reject with `UNAVAILABLE` if the browser does not have these methods. Before, they rejected with the raw error of the browser. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "ScreenOrientation\.(lock|unlock)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the app catches this error, handle `UNAVAILABLE` at each hit. Another plugin can export an object with the same name, so change only the files that import `ScreenOrientation` from `@capawesome/capacitor-screen-orientation`.

### App delegate after the Capacitor 9 upgrade

This is no change of the plugin. It is a check, because the Capacitor 9 upgrade of the app rewrites `ios/App/App/AppDelegate.swift` and can add a line that the plugin must replace. Do this check in every case, if the folder `ios` exists:

```bash
grep -n -A3 "supportedInterfaceOrientationsFor" ios/App/App/AppDelegate.swift
```

The method `application(_:supportedInterfaceOrientationsFor:)` must return the value of the plugin and must not call `ApplicationDelegateProxy`. If the output shows the call of `ApplicationDelegateProxy`, replace it:

```diff
-        ApplicationDelegateProxy.shared.application(application, supportedInterfaceOrientationsFor: window)
+        ScreenOrientation.getSupportedInterfaceOrientations()
```

The file must import the plugin: `import ScreenOrientationPlugin`, or `import CapawesomeCapacitorScreenOrientation` if `ios/App/Podfile` exists. If the command prints nothing, add the whole method as the reference file `capawesome-screen-orientation.md` of the `capacitor-plugins` skill shows it.

## `@capawesome/capacitor-singular`

**Version:** `0.2` (Capacitor 8: `0.1`)

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

### IPv6 address collection

The Singular SDK now collects the IPv6 address of the device by default, on Android since version `12.17.0` and on iOS since version `12.16.0`. Tell the user to check whether this changes the data disclosure of the app.

### Android Gradle variables

The plugin no longer reads `singularSdkVersion` (`com.singular.sdk:singular_sdk`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capawesome/capacitor-square-mobile-payments`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Android Gradle variables

The plugin no longer reads `squareMobilePaymentsSdkVersion` (`com.squareup.sdk:mobile-payments-sdk`, `com.squareup.sdk:mockreader-ui`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`. A constraint for another version must name both libraries.

### `paymentAttemptId` (Android)

On Android, the plugin now passes `paymentAttemptId` to Square as the payment attempt ID, like on iOS. Before, it was passed as the idempotency key. The app must generate a new `paymentAttemptId` for every payment attempt. If the SDK has already recorded the ID, the payment fails with `USAGE_ERROR` before the payment prompt appears. To retry a declined payment, keep the same `referenceId` and pass a new `paymentAttemptId`.

```bash
grep -rnE "paymentAttemptId" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check at each hit that the app does not use the same `paymentAttemptId` for a second attempt.

### `readerDidChange` event (iOS)

On iOS, the app can get more `readerDidChange` events with the change `STATUS_DID_CHANGE`, because the SDK now also reports when the firmware update status or the scheduled firmware update time of a reader changes. If the app has a `readerDidChange` listener, check that it can handle the extra events.

## `@capawesome/capacitor-superwall`

**Version:** `0.2` (Capacitor 8: `0.1`)

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

### Google Play Billing Library

On Android, the Superwall SDK has been updated to version `2.11.0`. Since version `2.8.0`, the SDK uses version `9.1.0` of the Google Play Billing Library. If another library in the app uses an older version of the Google Play Billing Library, Gradle now picks version `9.1.0` for it as well. See the [migration guide](https://developer.android.com/google/play/billing/migrate-gpblv9) for the changes of the library. Tell the user, and test the purchases of the app on Android.

### IP address collection

Since version `2.9.0`, the Superwall Android SDK collects the public IP address of the device for apps that use the Superwall MMP or set an AppsFlyer ID. Tell the user to check whether this changes the data safety form of the app.

### Android variables

The plugin no longer reads `superwallAndroidVersion` (`com.superwall.sdk:superwall-android`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

The `kotlin_version` variable is no longer used either, because the Android Gradle Plugin now compiles Kotlin itself. The plugin ignores the variable if the app still sets it.

The `androidxCoreKtxVersion` variable is replaced by `androidxCoreVersion`, because the plugin now depends on `androidx.core:core` and no longer on `androidx.core:core-ktx`.

```bash
grep -n "androidxCoreKtxVersion" android/variables.gradle
```

If there is a hit, check first whether the file already sets the new variable:

```bash
grep -n "androidxCoreVersion" android/variables.gradle
```

- This command prints a line: this is the normal case, because the Capacitor template sets `androidxCoreVersion`. Do not add a second line. Tell the user that the plugin now uses the value of `androidxCoreVersion`, and remove the `androidxCoreKtxVersion` line unless something else in the app still uses it.
- This command prints nothing: rename the variable and keep its value:

  ```diff
  -androidxCoreKtxVersion = '<version>'
  +androidxCoreVersion = '<version>'
  ```

## `@capawesome/capacitor-system-webview`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Variables

On Android, the default of the `androidxWebkitVersion` variable is now `1.17.1`. If `android/variables.gradle` sets this variable, the app keeps its own value and does not get the new default. Tell the user if that value is lower than `1.17.1`.

## `@capawesome/capacitor-tiktok-app-events`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Android Gradle variables

The plugin no longer reads `installReferrerVersion` (`com.android.installreferrer:installreferrer`) and `tiktokBusinessSdkVersion` (`com.github.tiktok:tiktok-business-android-sdk`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capawesome/capacitor-torch`

**Version:** `9` (Capacitor 8: `8`)

### Variables

On Android, the default of the `androidxCameraCoreVersion` variable is now `1.7.0`. If `android/variables.gradle` sets this variable, the app keeps its own value and does not get the new default. Tell the user if that value is lower than `1.7.0`.

### `isAvailable` on Web

On Web, the `isAvailable` method now resolves with `isAvailable: false` if the browser does not provide `navigator.mediaDevices`. Before, it rejected with an error. In such a browser, the `enable`, `disable`, `toggle` and `isEnabled` methods now reject with `UNAVAILABLE` instead of a `TypeError`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "Torch\.isAvailable\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the app catches the error of one of these calls to find out that the torch is not available, read `isAvailable` from the result instead.

### Devices without a torch

On Android and iOS, the `isEnabled` method now rejects with `UNAVAILABLE` on a device without a torch. Before, it resolved with `enabled: false`. On iOS, the `enable`, `disable` and `toggle` methods now reject with `UNAVAILABLE` on such a device. Before, they resolved. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "Torch\.(enable|disable|toggle|isEnabled)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Call `isAvailable` first or handle `UNAVAILABLE` at each hit.

## `@capawesome/capacitor-volume`

**Version:** `0.2` (Capacitor 8: `0.1`)

### `setVolume` on Android

On Android, the `setVolume` method now rejects with `UNAVAILABLE` on a device with a fixed volume. Before, it resolved without changing the volume. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "Volume\.setVolume\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Handle `UNAVAILABLE` at each hit.

## `@capawesome/capacitor-youtube-player`

**Version:** `0.2` (Capacitor 8: `0.1`)

### `error.data.code` removed

Errors that the plugin rejects on the Web no longer repeat the error code in `error.data.code`. Read the code from `error.code`, as on Android and iOS.

```bash
grep -rnE "data\??\.code" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each hit. Change only the hits that read the code of an error from this plugin:

```diff
-const code = error.data?.code;
+const code = error.code;
```

### Android Gradle variables

The plugin no longer reads `androidYoutubePlayerVersion` (`com.pierfrancescosoffritti.androidyoutubeplayer:core`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## Plugins without a breaking change of their own

- `@capawesome/capacitor-accessibility-preferences` (version `0.2`)
- `@capawesome/capacitor-action-sheet` (version `0.3`)
- `@capawesome-team/capacitor-android-battery-optimization` (version `9`)
- `@capawesome/capacitor-android-edge-to-edge-support` (version `9`)
- `@capawesome-team/capacitor-android-foreground-service` (version `9`)
- `@capawesome/capacitor-android-intent-launcher` (version `0.2`)
- `@capawesome/capacitor-app-language` (version `0.2`)
- `@capawesome/capacitor-app-launcher` (version `0.2`)
- `@capawesome/capacitor-app-tracking-transparency` (version `9`)
- `@capawesome/capacitor-apple-sign-in` (version `9`)
- `@capawesome/capacitor-asset-manager` (version `9`)
- `@capawesome/capacitor-audio-session` (version `9`)
- `@capawesome/capacitor-background-task` (version `9`)
- `@capawesome-team/capacitor-datetime-picker` (version `9`)
- `@capawesome/capacitor-device-info` (version `9`)
- `@capawesome/capacitor-exif` (version `0.2`)
- `@capawesome/capacitor-home-indicator` (version `0.2`)
- `@capawesome/capacitor-keep-awake` (version `9`)
- `@capawesome/capacitor-localization` (version `0.2`)
- `@capawesome/capacitor-mail-composer` (version `0.3`)
- `@capawesome/capacitor-maps-launcher` (version `0.2`)
- `@capawesome/capacitor-navigation-bar` (version `9`)
- `@capawesome/capacitor-network` (version `9`)
- `@capawesome/capacitor-nodejs` (version `0.4`)
- `@capawesome/capacitor-option-picker` (version `0.2`)
- `@capawesome/capacitor-pdf-generator` (version `0.2`)
- `@capawesome/capacitor-permissions` (version `9`)
- `@capawesome/capacitor-phone-dialer` (version `0.2`)
- `@capawesome/capacitor-privacy-screen` (version `0.2`)
- `@capawesome/capacitor-screen-brightness` (version `0.2`)
- `@capawesome/capacitor-screen-reader` (version `0.2`)
- `@capawesome/capacitor-screenshot` (version `9`)
- `@capawesome/capacitor-settings-launcher` (version `9`)
- `@capawesome/capacitor-shake` (version `0.2`)
- `@capawesome/capacitor-silent-mode` (version `0.2`)
- `@capawesome/capacitor-sim` (version `0.2`)
- `@capawesome/capacitor-sms-composer` (version `0.2`)
- `@capawesome/capacitor-tab-bar` (version `0.2`)
- `@capawesome/capacitor-text-interaction` (version `0.2`)
- `@capawesome/capacitor-text-zoom` (version `0.2`)
- `@capawesome/capacitor-thermal-state` (version `0.2`)
- `@capawesome/capacitor-toast` (version `0.2`)
- `@capawesome/capacitor-wallet` (version `0.2`)

# Background Runner

Event-based standalone JavaScript environment for executing code outside the webview.

**Package:** `@capacitor/background-runner`

**Platforms:** Android, iOS
**Documentation:** https://capacitorjs.com/docs/apis/background-runner

## Installation

```bash
npm install @capacitor/background-runner@4
npx cap sync
```

This installs version 4, the version for Capacitor 9. The plugin has its own version numbers. Read the Capacitor major of the project from `@capacitor/core` in `package.json` and install the package of this table:

| Capacitor | Install |
| --- | --- |
| 9 | `@capacitor/background-runner@4` |
| 8 | `@capacitor/background-runner@3` |
| 7 and 6 | `@capacitor/background-runner@2` |

## Configuration

### Capacitor Config

In `capacitor.config.json` (or `capacitor.config.ts`):

```json
{
  "plugins": {
    "BackgroundRunner": {
      "label": "com.example.background.task",
      "src": "runners/background.js",
      "event": "myCustomEvent",
      "repeat": true,
      "interval": 15,
      "autoStart": true
    }
  }
}
```

- `label` (string): The name of the runner. On iOS it must be the same ID as in `BGTaskSchedulerPermittedIdentifiers`.
- `src` (string): The path to the runner JavaScript file, relative to the app bundle.
- `event` (string): The event that is called when the OS runs the background task.
- `repeat` (boolean): Repeat the task based on `interval`.
- `interval` (number): Minutes after the app goes to the background until the task starts. With `repeat`, also the minutes between runs.
- `autoStart` (boolean): Register and schedule the task on app load.

### Runner file

Create the file that `src` points to inside the web assets of the app, so that the build copies it to the web directory. Every event handler must call `resolve()` or `reject()`.

```js
addEventListener('myCustomEvent', (resolve, reject, args) => {
  try {
    console.log('do something to update the system here');
    resolve();
  } catch (err) {
    reject(err);
  }
});
```

### iOS

1. Enable the Background Modes capability with the modes `Background fetch` and `Background processing`. In `ios/App/App/Info.plist` that is the `UIBackgroundModes` key. Add `location` for Geolocation and `remote-notification` for Push Notifications if the runner uses them.

```xml
<key>UIBackgroundModes</key>
<array>
  <string>fetch</string>
  <string>processing</string>
</array>
```

2. Add the task ID to `ios/App/App/Info.plist`. Use the same ID as `label` in the plugin configuration:

```xml
<key>BGTaskSchedulerPermittedIdentifiers</key>
<array>
  <string>com.example.background.task</string>
</array>
```

3. Edit `ios/App/App/AppDelegate.swift`:

```diff
 import UIKit
 import Capacitor
+import CapacitorBackgroundRunner

 func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
+    BackgroundRunnerPlugin.registerBackgroundTask()
+    BackgroundRunnerPlugin.handleApplicationDidFinishLaunching(launchOptions: launchOptions)
     return true
 }
```

4. Only for remote notifications. Add this method to `ios/App/App/AppDelegate.swift`:

```swift
func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
    BackgroundRunnerPlugin.dispatchEvent(event: "remoteNotification", eventArgs: userInfo) { result in
        switch result {
        case .success:
            completionHandler(.newData)
        case .failure:
            completionHandler(.failed)
        }
    }
}
```

5. Only for Geolocation. Add `NSLocationAlwaysUsageDescription` and `NSLocationWhenInUseUsageDescription` to `ios/App/App/Info.plist`.

### Android

In version 4, no additional setup is required. In version 3 or 2, add one line to the `flatDir` block in `android/app/build.gradle`:

```diff
 repositories {
     flatDir{
         dirs '../capacitor-cordova-android-plugins/src/main/libs', 'libs'
+        dirs '../../node_modules/@capacitor/background-runner/android/src/main/libs', 'libs'
     }
 }
```

Version 4 no longer uses this line. Remove it after an upgrade to version 4.

Only for Geolocation. Add to `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-feature android:name="android.hardware.location.gps" />
```

Only for local notifications:

- Android 13+: call `checkPermissions()` / `requestPermissions()` before sending notifications.
- Android 12+: scheduled notifications are only exact with this permission in `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" />
```

## Usage

```typescript
import { BackgroundRunner } from '@capacitor/background-runner';

await BackgroundRunner.dispatchEvent({
  label: 'com.example.background.task',
  event: 'myCustomEvent',
  details: {},
});
```

## Notes

- The runner has no DOM. Available Web APIs: `console`, `TextDecoder`, `TextEncoder`, `addEventListener`, `setTimeout`, `setInterval`, `clearTimeout`, `clearInterval`, `crypto`, `fetch` (only `method`, `headers` and `body`).
- Capacitor APIs inside the runner: `CapacitorDevice`, `CapacitorKV`, `CapacitorNotifications`, `CapacitorGeolocation`, `CapacitorWatch`, `CapacitorApp`.
- iOS: ~30 second runtime per invocation. iOS decides when and how often the task runs. Background tasks do not run in the simulator.
- Android: 10-minute max runtime, 15-minute minimum repeat interval.
- Runner context destroyed after resolve/reject. No state persistence between events.

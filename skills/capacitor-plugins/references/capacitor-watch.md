# Watch

Build watch interfaces in web code for display on paired Apple Watch devices. Experimental (CapacitorLABS). Support is not provided.

**Package:** `@capacitor/watch`

**Platforms:** iOS only
**Documentation:** https://github.com/ionic-team/CapacitorWatch

## Installation

```bash
npm install @capacitor/watch
npx cap sync
```

The latest version, 0.1.12, declares `@capacitor/core` `^5.0.0` as its peer dependency. In a project with a newer Capacitor version, npm stops with a peer dependency error. Tell the user that the plugin does not declare support for the Capacitor version of the project, and ask before any install that overrides the check.

## Configuration

### iOS

Steps 1, 2 and 4 to 7 change the Xcode project and create a watchOS target. Ask the user to do them in Xcode. The documentation shows each step with a screenshot.

1. Add the Background Modes capability to the App target with "Background Fetch", "Remote Notifications" and "Background Processing".
2. Add the Push Notification capability to the App target.
3. Edit `ios/App/App/AppDelegate.swift`:

```diff
 import UIKit
 import Capacitor
+import WatchConnectivity
+import CapacitorWatch

 func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
+    assert(WCSession.isSupported(), "This sample requires Watch Connectivity support!")
+    WCSession.default.delegate = CapWatchSessionDelegate.shared
+    WCSession.default.activate()
     return true
 }
```

4. Create a watchOS app target (File > New > Target > watchOS > App) with the bundle ID `[app-bundle-id].watchapp`, SwiftUI as the interface and Swift as the language.
5. Add the local Swift package `node_modules/@capacitor/watch/CapWatch-Watch-SPM` to the project and pick the watch app as the target (Xcode 15 or newer).
6. In the main file of the watch app, import `WatchConnectivity` and `iOS_capWatch_watch`. Replace `ContentView()` with:

```swift
CapWatchContentView()
    .onAppear {
        assert(WCSession.isSupported(), "This sample requires Watch Connectivity support!")
        WCSession.default.delegate = WatchViewModel.shared
        WCSession.default.activate()
    }
```

7. Add the Background Modes capability to the watch target with "Remote Notifications".

## Usage

```typescript
import { Watch } from '@capacitor/watch';

await Watch.updateWatchUI({
  watchUI: 'Text("Hello $name")\nButton("Tap Me", "tapCommand")',
});
await Watch.updateWatchData({ data: { name: 'World' } });

Watch.addListener('runCommand', (data: { command: string }) => {
  console.log('Watch command:', data.command);
});
```

## Notes

- Simulators do not support app-to-watch communication; physical devices required for testing.
- UI format: String-based with `Text()` and `Button()` components, one component per line, shown as a vertical scroll view. Variables use `$variableName` syntax.
- The second parameter of `Button()` is the command that the `runCommand` listener receives.
- The values in `updateWatchData({ data })` must be strings.
- The watch keeps the last UI from `updateWatchUI()`. Data from `updateWatchData()` is not kept.
- To receive watch events while the app is in the background, use `@capacitor/background-runner` with the `WatchConnectivity_didReceiveUserInfo` event.

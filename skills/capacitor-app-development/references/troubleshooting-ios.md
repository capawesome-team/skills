# iOS Troubleshooting

Common iOS issues and their solutions.

First detect the package manager of the project. `ios/App/Podfile` means CocoaPods. `ios/App/CapApp-SPM/Package.swift` means Swift Package Manager (SPM). The CocoaPods sections below do not apply to an SPM project.

## Build Issues

### Xcode 27 Requires the UIScene Lifecycle (Capacitor 8.5)

**Symptom**: The project has to build with Xcode 27, or the user asks about `SceneDelegate`, `UIScene` or `UIApplicationSceneManifest`.

Xcode 27 requires the UIScene lifecycle. Capacitor adopts it in version 8.5, as a breaking minor release for iOS. Updating the Capacitor packages alone does not break an app, because the core library still supports the AppDelegate path. To build with Xcode 27, the app project must adopt the scene lifecycle.

Check the state of the project:

```bash
grep -c "UIApplicationSceneManifest" ios/App/App/Info.plist
ls ios/App/App/SceneDelegate.swift
```

If the first command prints `0` or the file is missing, the project has not adopted the scene lifecycle. The change has four parts:

1. Update `@capacitor/core`, `@capacitor/ios` and `@capacitor/cli` to `^8.5.0`.
2. Add `ios/App/App/SceneDelegate.swift` and register it in the Xcode project.
3. Add the `UIApplicationSceneManifest` entry to `ios/App/App/Info.plist`.
4. Add the `application(_:configurationForConnecting:options:)` method to `ios/App/App/AppDelegate.swift`.

Apply them exactly as the official guide describes: https://capacitorjs.com/docs/updating/8-5. With the Capacitor MCP server, read it with `get_doc_page` and the path `updating/8-5`. The guide holds the full content of `SceneDelegate.swift`, the `Info.plist` entry and the `AppDelegate` method. Do not write these files from memory.

After the change, iOS no longer calls `application(_:open:options:)`, `application(_:continue:restorationHandler:)` and the foreground and background lifecycle methods on the `AppDelegate`. Custom code in those methods must move to the matching `SceneDelegate` methods. `didFinishLaunchingWithOptions`, `applicationWillTerminate` and the remote notification callbacks keep working in the `AppDelegate`.

If `Info.plist` contains these two lines inside the scene configuration, remove them. They make iOS create a second, unused view controller on every launch:

```diff
-<key>UISceneStoryboardFile</key>
-<string>Main</string>
```

### `pod install` Fails / CocoaPods Incompatible Versions

**Symptom**: `cd ios/App && pod install` fails or `CocoaPods could not find compatible versions for pod "..."`.

**Solutions**:
1. Delete `Podfile.lock` and `Pods` directory, then reinstall with repo update:
   ```bash
   cd ios/App && rm -rf Pods Podfile.lock && pod install --repo-update
   ```
2. Update the CocoaPods spec repo: `pod repo update`.
3. Ensure the correct Ruby and CocoaPods versions are installed: `pod --version`.
4. If using an M1/M2/M3 Mac, run via Rosetta if needed: `arch -x86_64 pod install`.
5. If the problem persists, check that all dependencies in the `Podfile` use compatible versions of the same pod (e.g., all Firebase plugins should use the same Firebase SDK version).

### Signing Errors

**Symptom**: Build fails with "Signing for App requires a development team" or "No signing certificate found."

**Solutions**: Signing needs the Apple account of the user. Hand these steps to the user:
1. Run `npx cap open ios` to open the project in Xcode.
2. Select the **App** target > **Signing & Capabilities** tab.
3. Enable **Automatically manage signing**.
4. Select a development team.
5. Verify the Bundle Identifier matches the one registered in the Apple Developer portal.

To build without a local signing setup, use Capawesome Cloud Native Builds (see the `capawesome-cloud` skill).

### Deployment Target Mismatch

**Symptom**: Build fails with "The iOS deployment target is set to X.X, but the range of supported deployment target versions is Y.Y to Z.Z.", or a plugin requires a higher deployment target than the app has.

**Solution**: Update the deployment target in `ios/App/App.xcodeproj/project.pbxproj`. Replace **all** occurrences of `IPHONEOS_DEPLOYMENT_TARGET` with the minimum of the Capacitor version in `package.json`:

- Capacitor 6: `13.0`
- Capacitor 7: `14.0`
- Capacitor 8: `15.0`

Example for Capacitor 8:

```diff
- IPHONEOS_DEPLOYMENT_TARGET = 14.0;
+ IPHONEOS_DEPLOYMENT_TARGET = 15.0;
```

Also update in `ios/App/Podfile` if using CocoaPods:

```diff
- platform :ios, '14.0'
+ platform :ios, '15.0'
```

Then run: `cd ios/App && pod install`.

A plugin can require a higher target than Capacitor itself. In that case use the value from the plugin's documentation.

### SPM Package Resolution Fails

**Symptom**: Xcode shows "Package resolution failed" or "Cannot resolve package dependencies."

**Solutions**:
1. Run `npx cap sync ios`. It regenerates `ios/App/CapApp-SPM/Package.swift` from the installed plugins. Read its output for warnings about plugins that do not support SPM.
2. Ask the user to reset the caches in Xcode: File > Packages > Reset Package Caches, then File > Packages > Resolve Package Versions.
3. Delete the SPM cache: `rm -rf ~/Library/Caches/org.swift.swiftpm` and `rm -rf ios/App/App.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/`.
4. If two plugins collide by package identity or target name, add `experimental.ios.spm.packageOptions` for the plugin as its documentation describes (see `references/app-configuration.md`). This needs Capacitor CLI 8.4.0 or later.

### `could not find module 'Capacitor' for target 'x86_64-apple-ios-simulator'`

**Symptom**: Build fails because the `Capacitor` module is not available for the `x86_64` simulator architecture.

**Solution** (CocoaPods projects): Add a `post_install` hook to `ios/App/Podfile`:

```ruby
post_install do |installer|
    installer.pods_project.targets.each do |target|
        target.build_configurations.each do |config|
            config.build_settings['ONLY_ACTIVE_ARCH'] = 'NO'
            config.build_settings['EXCLUDED_ARCHS[sdk=iphonesimulator*]'] = 'arm64'
        end
    end
end
```

Then run: `cd ios/App && pod install`.

### `value of type 'WKWebView' has no member 'isInspectable'`

**Symptom**: Build fails with this error when using an outdated Xcode version.

**Solution**: `isInspectable` requires Xcode 15 or later. Use the Xcode version the Capacitor version needs: 15.0+ for Capacitor 6, 16.0+ for Capacitor 7, 26.0+ for Capacitor 8. Check the installed version with `xcodebuild -version`.

If this occurs in GitHub Actions, the runner image is pinned to an old Xcode version. Pin a specific macOS image:

```diff
- runs-on: macos-latest
+ runs-on: macos-15
```

Note: `macos-latest` does not always map to the newest available Xcode. Check which Xcode versions the chosen image contains and select the one the Capacitor version needs.

### Module Not Found

**Symptom**: `No such module 'Capacitor'` or `No such module 'PluginName'`.

**Solutions**:
1. Run `npx cap sync ios`.
2. If using CocoaPods: `cd ios/App && pod install`.
3. In Xcode: Product > Clean Build Folder (Shift+Cmd+K).
4. Close and reopen Xcode.
5. Verify the plugin's iOS implementation exists in `node_modules/<plugin>/ios/`.

## Runtime Issues

### Blank Screen

A blank screen can have many causes.

#### With Live Reload

1. The development server must bind to all network interfaces, not just `localhost`. Use the `--external` flag:
   ```bash
   ionic cap run ios -l --external
   ```
2. Verify the device can access the development server by opening the URL in the device's browser. The device must be on the same network and not blocked by a firewall.
3. Check that Content Security Policy (CSP) or other security mechanisms are not blocking content — open Safari Web Inspector and check the Console.

#### Without Live Reload

1. **Web assets not copied**: Run `npx cap sync ios`.
2. **Wrong `webDir`**: Verify `webDir` in `capacitor.config.ts` matches the web build output directory.
3. **Angular browserslist**: If using Angular, ensure `.browserslistrc` or `browserslist` includes the required browser versions. The Angular CLI uses this for code optimization.
4. **JavaScript error**: Open Safari Web Inspector (Develop > [Device] > [WebView]) and check the Console.

### Plugin Not Found at Runtime

**Symptom**: `"PluginName" plugin is not implemented` or `Capacitor plugin "PluginName" not found`.

**Solutions**:
1. Verify the plugin is installed and listed in `package.json`.
2. Run `npx cap sync ios`.
3. Make sure no conflicting plugin is installed (e.g., two different push notification plugins).
4. Make sure `WKAppBoundDomains` is **not** in `ios/App/App/Info.plist` — this key restricts domain access and breaks plugin injection into the WebView.
5. If using CocoaPods: Verify the plugin pod is in `ios/App/Podfile` and run `cd ios/App && pod install`. Ensure no warnings appear during sync.
6. If using SPM: Verify the plugin is listed in `ios/App/CapApp-SPM/Package.swift`. If it is missing, the plugin does not support SPM or `npx cap sync ios` was not run.
7. Make sure the Node.js version fits the Capacitor version: 18+ for Capacitor 6, 20+ for Capacitor 7, 22+ for Capacitor 8. Run `node -v` and `npm -v`.
8. Run `npx cap doctor` to verify the Capacitor versions. With npm 12 and Capacitor CLI 8.6.0 or later, it also lists packages whose install scripts npm blocked.
9. Make sure only one version of Xcode is installed. Check with `xcode-select -p`.

### App Transport Security (ATS) Blocking HTTP

**Symptom**: Network requests to HTTP URLs fail silently or with ATS errors.

**Solution**: iOS blocks cleartext (HTTP) traffic by default. Options:
1. Use HTTPS for all API endpoints (recommended).
2. For development only, add an ATS exception in `ios/App/App/Info.plist`:

```diff
 <dict>
+    <key>NSAppTransportSecurity</key>
+    <dict>
+        <key>NSAllowsArbitraryLoads</key>
+        <true/>
+    </dict>
 </dict>
```

**Do not ship this in production.** For specific domains, use `NSExceptionDomains` instead.

### Keyboard Pushes Content Up

**Symptom**: The keyboard pushes the WebView content up, causing layout issues.

**Solution**: Configure the `@capacitor/keyboard` plugin in `capacitor.config.ts`:

```typescript
const config: CapacitorConfig = {
  plugins: {
    Keyboard: {
      resize: 'none',           // 'body', 'ionic', 'native', 'none'
      resizeOnFullScreen: false, // Required when using edge-to-edge plugins
    },
  },
};
```

### Camera/Permission Issues

**Symptom**: Camera, photo library, or other permission-protected features do not work.

**Solutions**:
1. Verify usage descriptions are in `ios/App/App/Info.plist`:
   ```xml
   <key>NSCameraUsageDescription</key>
   <string>This app uses the camera to take photos.</string>
   <key>NSPhotoLibraryUsageDescription</key>
   <string>This app accesses the photo library to select photos.</string>
   ```
2. Each permission requires a human-readable usage description. Without it, the app crashes when requesting the permission.
3. If the user denied the permission, it cannot be re-requested. Guide them to Settings > [App] > Permissions.

### Push Notifications Not Received on Simulator

iOS simulators do not support push notifications. Test on a physical device. For push notification setup, use the `capacitor-push-notifications` skill.

## Debugging

### Safari Web Inspector

The WebView of a development build is inspectable by default. Set `ios.webContentsDebuggingEnabled: true` in `capacitor.config.ts` only to inspect a release build, and never for a store build.

1. On the iOS device/simulator: Settings > Safari > Advanced > Web Inspector (enable).
2. On macOS: Safari > Settings > Advanced > Show features for web developers.
3. Run the app, then in Safari: Develop > [Device Name] > [WebView].

### Xcode Console

Native logs appear in Xcode's Debug area (View > Debug Area > Activate Console). Filter by `Capacitor` to see bridge-related messages.

### Common Log Messages

- `Loading app at capacitor://localhost` — Normal startup message.
- `Unable to determine the main bundle path` — Web assets not found. Run `npx cap sync`.
- `Plugin "X" is not implemented` — Plugin has no iOS implementation or is not installed.

## Other Issues

### Version 70 Error

**Symptom**: `Unable to find compatibility version string for object version '70'.`

This is caused by Xcode when adding an extension file to the project.

**Solution**: Open `ios/App/App.xcodeproj/project.pbxproj` and change `objectVersion` from `70` to `60`:

```diff
- objectVersion = 70;
+ objectVersion = 60;
```

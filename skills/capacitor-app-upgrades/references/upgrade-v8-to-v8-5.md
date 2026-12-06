# Upgrade: Capacitor 8.0 to 8.4 → 8.5 (iOS UIScene Lifecycle)

> **Note:** Do not run `npx cap migrate`. Apply all steps below by hand, so that every change is visible and uses the version of this step.

Capacitor 8.5 adopts the iOS UIScene lifecycle. Xcode 27 requires it, and the upgrade to Capacitor 9 in `upgrade-v8-to-v9.md` starts from it. All changes are iOS only. Android and the web code stay as they are.

Updating the packages alone does not break the app. The core library still supports the old `AppDelegate` path. To build with Xcode 27, the app project needs one new file, one `Info.plist` entry and one method in `AppDelegate.swift`.

## Step 1: Check Whether This Upgrade Applies

Apply this file only if both of these are true:

1. `@capacitor/core` in `package.json` has the major version 8.
2. The folder `ios/` exists.

The signal for the lifecycle is the key `UIApplicationSceneManifest` in `ios/App/App/Info.plist`. Read the file and choose one of the four cases:

| `Info.plist` has the key `UIApplicationSceneManifest` | `ios/App/App/SceneDelegate.swift` exists | What to do |
| --- | --- | --- |
| No | No | The app is on the old lifecycle. Apply Steps 2 to 8. |
| No | Yes | The app is on the old lifecycle. The file came from a newer template, for example after a new `npx cap add ios`. Apply Steps 2 to 8. Step 3 keeps the existing file. Step 6 is only needed if the file is not registered yet. |
| Yes | Yes | The app is on the UIScene lifecycle. Do only the check for `UISceneStoryboardFile` in Step 4, then Step 8. |
| Yes | No | Read the value of `UISceneDelegateClassName` in the manifest. If it names another class than `SceneDelegate`, the app has its own scene delegate. Do only the check in Step 4, then Step 8. If it names `SceneDelegate`, the file is missing. Apply Steps 3, 5 and 6, the check in Step 4, then Step 8. |

Do **not** decide by the file `SceneDelegate.swift` alone. The file can exist while the manifest and the hook in `AppDelegate.swift` are missing.

At the end of this file the project must have all three parts: the key `UIApplicationSceneManifest` in `Info.plist`, the method `application(_:configurationForConnecting:options:)` in `AppDelegate.swift`, and one `SceneDelegate.swift` that is registered once in `project.pbxproj`.

## Step 2: Update Capacitor Dependencies

```bash
npm i @capacitor/core@8 @capacitor/ios@8
npm i -D @capacitor/cli@8
```

If `@capacitor/android` is listed in `package.json`, update it too so that all Capacitor packages have the same version:

```bash
npm i @capacitor/android@8
```

Confirm that the installed version is 8.5.0 or later:

```bash
npm ls @capacitor/ios
```

## Step 3: Add SceneDelegate.swift

If the file `ios/App/App/SceneDelegate.swift` already exists, do **not** create or overwrite it. Read it and check that it creates the window with a `CAPBridgeViewController` and forwards to `SceneDelegateProxy.shared`, as the content below does. A file from the Capacitor template does this. Then apply only the note on a custom subclass at the end of this step.

If the file does not exist, create `ios/App/App/SceneDelegate.swift` with this content. The same file works for SPM and CocoaPods projects.

```swift
import UIKit
import Capacitor

class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    var window: UIWindow?

    func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
        guard let windowScene = scene as? UIWindowScene else { return }

        window = UIWindow(windowScene: windowScene)
        window?.rootViewController = CAPBridgeViewController()
        window?.makeKeyAndVisible()

        SceneDelegateProxy.shared.scene(scene, willConnectTo: session, options: connectionOptions)
    }

    func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
        SceneDelegateProxy.shared.scene(scene, openURLContexts: URLContexts)
    }

    func scene(_ scene: UIScene, continue userActivity: NSUserActivity) {
        SceneDelegateProxy.shared.scene(scene, continue: userActivity)
    }
}
```

The scene delegate creates the window and the root view controller in code. `Main.storyboard` no longer provides them.

If the app uses a custom subclass of `CAPBridgeViewController`, create an instance of that subclass in place of `CAPBridgeViewController()`. To find a subclass, search `ios/App/App/` for `: CAPBridgeViewController`. Also read `ios/App/App/Base.lproj/Main.storyboard`. A `customClass` attribute with a value other than `CAPBridgeViewController` names the subclass.

## Step 4: Add the Scene Manifest to Info.plist

If `ios/App/App/Info.plist` has no key `UIApplicationSceneManifest`, add it inside the top-level `<dict>`. The position inside the `<dict>` does not matter.

```diff
 <dict>
+	<key>UIApplicationSceneManifest</key>
+	<dict>
+		<key>UIApplicationSupportsMultipleScenes</key>
+		<false/>
+		<key>UISceneConfigurations</key>
+		<dict>
+			<key>UIWindowSceneSessionRoleApplication</key>
+			<array>
+				<dict>
+					<key>UISceneConfigurationName</key>
+					<string>Default Configuration</string>
+					<key>UISceneDelegateClassName</key>
+					<string>$(PRODUCT_MODULE_NAME).SceneDelegate</string>
+				</dict>
+			</array>
+		</dict>
+	</dict>
 	<key>CFBundleDevelopmentRegion</key>
```

Check for `UISceneStoryboardFile` in every case, also when the manifest was already there. Projects from the Capacitor 8 template can have this key. If `Info.plist` has a scene configuration with the key `UISceneStoryboardFile`, remove these two lines. With this key iOS creates a second, unused `CAPBridgeViewController` from `Main.storyboard` on every launch.

```diff
-					<key>UISceneStoryboardFile</key>
-					<string>Main</string>
```

Keep the key only if the scene delegate of the app takes its window from the storyboard and does not create one in code.

## Step 5: Add the Scene Configuration Hook to AppDelegate.swift

Search `ios/App/App/AppDelegate.swift` for `configurationForConnecting`. If the class already has this method, do not add it again. Otherwise add this method inside the `AppDelegate` class:

```diff
 class AppDelegate: UIResponder, UIApplicationDelegate {
 
     var window: UIWindow?
+
+    func application(_ application: UIApplication,
+                     configurationForConnecting connectingSceneSession: UISceneSession,
+                     options: UIScene.ConnectionOptions) -> UISceneConfiguration {
+        let config = UISceneConfiguration(name: "Default Configuration",
+                                          sessionRole: connectingSceneSession.role)
+        config.delegateClass = SceneDelegate.self
+        return config
+    }
```

With the scene manifest in place, iOS no longer calls these `AppDelegate` methods:

- `application(_:open:options:)`
- `application(_:continue:restorationHandler:)`
- `applicationDidBecomeActive`, `applicationWillResignActive`, `applicationDidEnterBackground`, `applicationWillEnterForeground`

These methods can stay in the file or be removed. They no longer run. If one of them holds code of the app, move that code as described in Step 7 before the next build.

These `AppDelegate` methods keep working: `application(_:didFinishLaunchingWithOptions:)`, `applicationWillTerminate`, and the remote notification callbacks (push token registration and delivery).

## Step 6: Register SceneDelegate.swift in the Xcode Project

`SceneDelegate.swift` must be part of the `App` target exactly once. Search `ios/App/App.xcodeproj/project.pbxproj` for `SceneDelegate.swift in Sources`. If the text occurs, the file is already registered. Skip this step and do not add a second entry.

If the text does not occur, edit `ios/App/App.xcodeproj/project.pbxproj`. The file needs four entries. Each entry sits next to the matching entry of `AppDelegate.swift`.

First confirm that the IDs `9582B6822FE993A50072D4E8` and `9582B6832FE993A70072D4E8` do not occur in `project.pbxproj`. If one occurs, replace it in all diffs below with another 24-character uppercase hexadecimal string that does not occur in the file.

1. Add a `PBXBuildFile` entry below the entry of `AppDelegate.swift`:

   ```diff
    		504EC3081FED79650016851F /* AppDelegate.swift in Sources */ = {isa = PBXBuildFile; fileRef = 504EC3071FED79650016851F /* AppDelegate.swift */; };
   +		9582B6832FE993A70072D4E8 /* SceneDelegate.swift in Sources */ = {isa = PBXBuildFile; fileRef = 9582B6822FE993A50072D4E8 /* SceneDelegate.swift */; };
   ```

2. Add a `PBXFileReference` entry below the entry of `AppDelegate.swift`:

   ```diff
    		504EC3071FED79650016851F /* AppDelegate.swift */ = {isa = PBXFileReference; lastKnownFileType = sourcecode.swift; path = AppDelegate.swift; sourceTree = "<group>"; };
   +		9582B6822FE993A50072D4E8 /* SceneDelegate.swift */ = {isa = PBXFileReference; lastKnownFileType = sourcecode.swift; path = SceneDelegate.swift; sourceTree = "<group>"; };
   ```

3. Add the file to the `App` group. This is the `PBXGroup` whose `children` list holds `AppDelegate.swift`:

   ```diff
    				504EC3071FED79650016851F /* AppDelegate.swift */,
   +				9582B6822FE993A50072D4E8 /* SceneDelegate.swift */,
   ```

4. Add the file to the `PBXSourcesBuildPhase` of the `App` target. This is the `files` list that holds `AppDelegate.swift in Sources`:

   ```diff
    				504EC3081FED79650016851F /* AppDelegate.swift in Sources */,
   +				9582B6832FE993A70072D4E8 /* SceneDelegate.swift in Sources */,
   ```

The IDs of `AppDelegate.swift` in the project can differ from the ones shown. Keep the existing lines as they are and only add the new lines.

## Step 7: Audit Custom Native Code

Most apps need nothing beyond the steps above. Search `ios/App/` and the native code of local plugins for these patterns:

| Pattern | Action |
| ------- | ------ |
| `UIApplication.shared.applicationState` | Still works in a single-scene app. In scene-aware code, read the `activationState` of the window scene instead. |
| Custom code in `application(_:open:options:)` or `application(_:continue:restorationHandler:)` in `AppDelegate.swift` | Move it into `scene(_:openURLContexts:)` or `scene(_:continue:)` in `SceneDelegate.swift`, next to the `SceneDelegateProxy` call. |
| Custom code in `applicationDidBecomeActive`, `applicationWillResignActive`, `applicationDidEnterBackground` or `applicationWillEnterForeground` | Move it into the matching `SceneDelegate` methods (`sceneDidBecomeActive`, `sceneWillResignActive`, `sceneDidEnterBackground`, `sceneWillEnterForeground`), or observe the `UIApplication` notifications, which still fire. |
| Observers of `.capacitorOpenURL` or `.capacitorOpenUniversalLink` | No change. The payload is the same on the scene path. |
| `tmpWindow` or `TmpViewController` | Both were removed. Delete the code that uses them. Use the `viewController` of the bridge to present screens. |

## Step 8: Sync and Test

```bash
npx cap sync ios
```

Run the app on a simulator or a device:

```bash
npx cap run ios --target <ios-target-id>
```

Get the target ID with `npx cap run ios --list`. Without `--target` the CLI asks for a device in the terminal when more than one is available.

Confirm these points. Ask the user to check the ones that need a person:

- The app launches and shows the web app.
- Sending the app to the background and bringing it back fires the JavaScript `pause` and `resume` events.
- A custom URL scheme opens the app when the app was closed and when the app was running. Check the `appUrlOpen` listener and `App.getLaunchUrl()`.
- Universal links open the app, if the app uses them.

## Error Handling

* If the build fails with `Cannot find 'SceneDelegate' in scope`, the file is not part of the `App` target. Repeat Step 6 and check all four entries.
* If the build fails because `SceneDelegate.swift` is compiled twice, the file is registered twice in `project.pbxproj`. Remove the second set of four entries (Step 6).
* If the app builds but stays on the old lifecycle, `Info.plist` has no key `UIApplicationSceneManifest` or `AppDelegate.swift` has no `configurationForConnecting` method. Apply Steps 4 and 5.
* If the build fails with `Cannot find 'SceneDelegateProxy' in scope`, `@capacitor/ios` is older than 8.5.0. Repeat Step 2, then run `npx cap sync ios`.
* If Xcode cannot open the project after Step 6, `project.pbxproj` is damaged. Restore the file from version control and add the four lines again. Add whole lines only.
* If the app shows a black screen after launch, check that `UISceneDelegateClassName` in `Info.plist` is `$(PRODUCT_MODULE_NAME).SceneDelegate` and that `SceneDelegate.swift` calls `window?.makeKeyAndVisible()`.
* If deep links stopped working, custom code is still in `application(_:open:options:)` in `AppDelegate.swift`. Move it as described in Step 7.

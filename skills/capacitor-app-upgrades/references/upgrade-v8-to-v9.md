# Upgrade: Capacitor 8 → 9

> **Note:** Do not run `npx cap migrate`. Apply all steps below by hand, so that every change is visible and uses the version of this step.

Source of all steps: the official guide [Updating to 9.0](https://capacitorjs.com/docs/v9/updating/9-0).

## Step 1: Check the Starting Point

Apply this file only if `@capacitor/core` in `package.json` has the major version 8.

Capacitor 9 requires Node.js 24 or later, Xcode 27.0 or later and Android Studio 2026.1.4 or later. Check the tools with `node --version` and `xcodebuild -version`. If a tool is older, stop and tell the user which tool to update.

If the folder `ios/` exists, check the lifecycle of the iOS app. This file starts from an app on the UIScene lifecycle of Capacitor 8.5. The signal is the key `UIApplicationSceneManifest` in `ios/App/App/Info.plist`:

- If `Info.plist` has no key `UIApplicationSceneManifest`, the app is on the old lifecycle. Apply `upgrade-v8-to-v8-5.md` first, then return to this file. Step 1 of that file lists all cases.
- If the key exists, the app is on the UIScene lifecycle. Continue with Step 2.

Do **not** decide by the file `ios/App/App/SceneDelegate.swift`. It can exist while the manifest is missing.

## Step 2: Update Capacitor Dependencies

Update all `@capacitor/*` packages to v9:

```bash
npm i @capacitor/core@9 @capacitor/android@9 @capacitor/ios@9
npm i -D @capacitor/cli@9
```

Leave out a platform package that is not listed in `package.json`.

Always name the version `9` in these commands. It installs the newest Capacitor 9 release. Do not use the `latest` tag and do not leave the version out. Both can install a newer major version than this step covers.

Confirm the result:

```bash
npm ls @capacitor/core @capacitor/cli
```

Both packages must show a version that starts with `9.`.

Update the Capacitor plugins as well (see Step 9).

If an `npm i` command fails with `ERESOLVE`, an installed plugin does not allow `@capacitor/core` 9 in its peer dependencies. Find the version of that plugin for Capacitor 9 (Step 9, or `plugin-versions.md` for a plugin of the scopes `@capawesome`, `@capawesome-team`, `@capacitor-firebase` and `@capacitor-mlkit`) and add it to the same command, for example `npm i @capacitor/core@9 @capacitor/android@9 @capacitor/ios@9 <plugin>@<version>`. If no such version exists, stop and tell the user which plugin blocks the upgrade. Do not use `--force` or `--legacy-peer-deps` without the user's consent.

## Step 3: Update Android Project Variables

Skip Steps 3 and 4 if the folder `android/` does not exist.

Open `android/variables.gradle` and update to the following minimum values:

```groovy
minSdkVersion = 26
compileSdkVersion = 37
targetSdkVersion = 37
androidxActivityVersion = '1.13.0'
androidxAppCompatVersion = '1.8.0'
androidxCoordinatorLayoutVersion = '1.3.0'
androidxCoreVersion = '1.19.1'
androidxFragmentVersion = '1.9.1'
coreSplashScreenVersion = '1.2.0'
androidxWebkitVersion = '1.17.1'
junitVersion = '4.13.2'
androidxJunitVersion = '1.3.0'
androidxEspressoCoreVersion = '3.7.0'
cordovaAndroidVersion = '15.1.0'
```

## Step 4: Update Android Gradle Configuration

### 4a: Update Gradle plugin to 9.4.1

In `android/build.gradle`, update the Android Gradle plugin:

```diff
 dependencies {
-    classpath 'com.android.tools.build:gradle:8.13.0'
+    classpath 'com.android.tools.build:gradle:9.4.1'
 }
```

### 4b: Update Google Services plugin (if used)

In `android/build.gradle`:

```diff
 dependencies {
-    classpath 'com.google.gms:google-services:4.4.4'
+    classpath 'com.google.gms:google-services:4.5.0'
 }
```

### 4c: Update Gradle wrapper to 9.8.2

In `android/gradle/wrapper/gradle-wrapper.properties`:

```diff
-distributionUrl=https\://services.gradle.org/distributions/gradle-8.14.3-all.zip
+distributionUrl=https\://services.gradle.org/distributions/gradle-9.8.2-all.zip
```

The wrapper JAR and the wrapper scripts are regenerated in Step 10, after all other Gradle files are updated.

### 4d: Clean up gradle.properties

The AGP Upgrade Assistant of Android Studio writes flags into `android/gradle.properties` that keep the behavior of AGP 8. A Capacitor 9 app needs none of them. Two of them break the build: `android.builtInKotlin=false` and `android.sdk.defaultTargetSdkToCompileSdkIfUnset=false`. Remove every one of these lines that exists:

```diff
-android.defaults.buildfeatures.resvalues=true
-android.sdk.defaultTargetSdkToCompileSdkIfUnset=false
-android.enableAppCompileTimeRClass=false
-android.usesSdkInManifest.disallowed=false
-android.uniquePackageNames=false
-android.dependency.useConstraints=true
-android.r8.strictFullModeForKeepRules=false
-android.r8.optimizedResourceShrinking=false
-android.builtInKotlin=false
-android.newDsl=false
```

If the file has none of these lines, change nothing.

### 4e: Remove targetSdkVersion from the app module

AGP 9 takes `targetSdkVersion` from `compileSdkVersion` when it is not set. In `android/app/build.gradle`:

```diff
 defaultConfig {
     applicationId "com.getcapacitor.app"
     minSdkVersion rootProject.ext.minSdkVersion
-    targetSdkVersion rootProject.ext.targetSdkVersion
     versionCode 1
     versionName "1.0"
 }
```

Keep `targetSdkVersion = 37` in `android/variables.gradle`.

### 4f: Rename the default ProGuard file

AGP 9 removed `proguard-android.txt`. In `android/app/build.gradle`:

```diff
 buildTypes {
     release {
         minifyEnabled false
-        proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
+        proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
     }
 }
```

### 4g: Turn on R8 in release builds

New Capacitor 9 apps build the release with R8. R8 shrinks, optimizes and obfuscates the code. Google Play will require code optimization for larger apps from February 2027. In `android/app/build.gradle`:

```diff
 buildTypes {
     release {
-        minifyEnabled false
+        minifyEnabled true
         proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
     }
 }
```

R8 runs only in release builds. A feature can work in a debug build and fail in a release build. Tell the user that R8 is now on and that a release build must be tested after the upgrade. If something fails only in the release build, see [Using R8](https://capacitorjs.com/docs/v9/android/troubleshooting#using-r8). If the user wants to keep R8 off, leave `minifyEnabled false`.

### 4h: Declare dependency versions in the app module

`android/app/build.gradle` uses version variables from `android/variables.gradle`. Gradle 9.6 deprecates the implicit lookup in the parent project, and Gradle 10 turns it into an error. Declare the variables at the top of `android/app/build.gradle`:

```diff
 apply plugin: 'com.android.application'
 
+def androidxAppCompatVersion = rootProject.ext.androidxAppCompatVersion
+def androidxCoordinatorLayoutVersion = rootProject.ext.androidxCoordinatorLayoutVersion
+def coreSplashScreenVersion = rootProject.ext.coreSplashScreenVersion
+def junitVersion = rootProject.ext.junitVersion
+def androidxJunitVersion = rootProject.ext.androidxJunitVersion
+def androidxEspressoCoreVersion = rootProject.ext.androidxEspressoCoreVersion
+
 android {
```

These are the variables of the Capacitor template. If `android/app/build.gradle` uses another variable from `android/variables.gradle`, declare it in the same way.

### 4i: Migrate core-ktx to core

`androidx.core:core` 1.19.0 includes everything from `core-ktx`. Search all `build.gradle` files under `android/` for `core-ktx`. If the app depends on `core-ktx` with a version below `1.19.0`, the build can fail with a duplicate class error. Depend on `core` instead:

```diff
 dependencies {
-    implementation "androidx.core:core-ktx:1.17.0"
+    implementation "androidx.core:core:1.19.1"
 }
```

### 4j: Remove the standalone Kotlin plugin and jcenter()

AGP 9 bundles the Kotlin Gradle plugin (Kotlin `2.2.10`). If a `build.gradle` file under `android/` still applies `kotlin-android` or declares `kotlin-gradle-plugin` or `kotlin-stdlib`, remove these lines. Keeping them causes a duplicate plugin build failure:

```diff
 buildscript {
     dependencies {
         classpath 'com.android.tools.build:gradle:9.4.1'
-        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:2.2.20"
     }
 }
-apply plugin: 'kotlin-android'
 
 dependencies {
-    implementation "org.jetbrains.kotlin:kotlin-stdlib:2.2.20"
 }
```

Gradle 9 removes the `jcenter()` repository helper. Replace **all** occurrences in the `build.gradle` files under `android/`:

```diff
 repositories {
     google()
-    jcenter()
+    mavenCentral()
 }
```

If `mavenCentral()` is already listed in the same block, only delete the `jcenter()` line.

### 4k: Remove the fixed Cordova references

Capacitor 9 adds the Cordova compatibility layer only when a Cordova plugin is installed. The Cordova runtime moved into its own Android module, `capacitor-cordova-android`. The files that `npx cap sync` generates (`android/capacitor.settings.gradle` and `android/app/capacitor.build.gradle`) now add the Cordova module when it is needed. Remove the fixed references from the files that the CLI does not regenerate.

In `android/settings.gradle`:

```diff
 include ':app'
-include ':capacitor-cordova-android-plugins'
-project(':capacitor-cordova-android-plugins').projectDir = new File('./capacitor-cordova-android-plugins/')
 
 apply from: 'capacitor.settings.gradle'
```

In `android/app/build.gradle`:

```diff
-repositories {
-    flatDir{
-        dirs '../capacitor-cordova-android-plugins/src/main/libs', 'libs'
-    }
-}
-
 dependencies {
     ...
-    implementation project(':capacitor-cordova-android-plugins')
 }
```

If the app uses `.aar` files from `android/app/libs` by name, keep a `repositories` block for that folder:

```groovy
repositories {
    flatDir {
        dirs 'libs'
    }
}
```

If these lines stay and no Cordova plugin is installed, the Gradle build fails with `Could not get unknown property 'cdvPluginPostBuildExtras' for project ':capacitor-cordova-android-plugins'`.

If native code of the app uses classes of the Cordova compatibility layer (for example `com.getcapacitor.cordova.CordovaPlugin`) and no Cordova plugin is installed, either remove that code or set `forceCordovaInclusion: true` in the Capacitor config file.

## Step 5: Update iOS Configuration

Skip Steps 5 to 7 if the folder `ios/` does not exist.

### 5a: Raise iOS deployment target to 16.0

In `ios/App/App.xcodeproj/project.pbxproj`, update **all** occurrences of `IPHONEOS_DEPLOYMENT_TARGET` from `15.0` to `16.0`:

```diff
-IPHONEOS_DEPLOYMENT_TARGET = 15.0;
+IPHONEOS_DEPLOYMENT_TARGET = 16.0;
```

There are typically 4 occurrences (Debug and Release for both the project and the app target). Update all of them. If an occurrence has another value below `16.0`, set it to `16.0` too. Leave a higher value as it is.

### 5b: Update Podfile (if using CocoaPods)

Apply this sub-step only if the file `ios/App/Podfile` exists. In `ios/App/Podfile`:

```diff
-platform :ios, '15.0'
+platform :ios, '16.0'
```

CocoaPods still works with Capacitor 9. CocoaPods Trunk was expected to become read-only on December 2, 2026. After that, no new pod versions can be published. Swift Package Manager is the default for new projects. To move the project to Swift Package Manager, use the `capacitor-app-spm-migration` skill. This is not part of this upgrade.

### 5c: Apply the recommended Xcode build settings (only on request)

Skip this sub-step unless the user asks for these settings. `npx cap migrate` turns on build settings that Apple recommends. They are optional. New Capacitor 9 projects do not set them, and an app builds without them.

| Build setting | Value | Note |
| ------------- | ----- | ---- |
| `CLANG_WARN_DEPRECATED_OBJC_IMPLEMENTATIONS` | `YES` | Adds compiler warnings. |
| `CLANG_WARN_OBJC_IMPLICIT_RETAIN_SELF` | `YES` | Adds compiler warnings. |
| `CLANG_WARN_QUOTED_INCLUDE_IN_FRAMEWORK_HEADER` | `YES` | Adds compiler warnings. |
| `STRING_CATALOG_GENERATE_SYMBOLS` | `YES` | Generates Swift symbols for String Catalog keys. |
| `ENABLE_USER_SCRIPT_SANDBOXING` | `YES` | SPM projects only. Run Script phases can only read and write the files they declare. |

To apply them, edit `ios/App/App.xcodeproj/project.pbxproj`. Add the lines to **every** `buildSettings = {` block of the file. These are the build configurations of the project and of each target. The position inside the block does not matter.

```diff
 			buildSettings = {
+				CLANG_WARN_DEPRECATED_OBJC_IMPLEMENTATIONS = YES;
+				CLANG_WARN_OBJC_IMPLICIT_RETAIN_SELF = YES;
+				CLANG_WARN_QUOTED_INCLUDE_IN_FRAMEWORK_HEADER = YES;
+				ENABLE_USER_SCRIPT_SANDBOXING = YES;
+				STRING_CATALOG_GENERATE_SYMBOLS = YES;
```

If a block already has a line for a setting, set its value to `YES` and do not add a second line.

If the file `ios/App/Podfile` exists, leave out `ENABLE_USER_SCRIPT_SANDBOXING`. It breaks the script phases that CocoaPods adds. If the App target has Run Script phases of the app, tell the user that each script must list the files it reads as input files and the files it writes as output files.

## Step 6: Update Swift Package Manager Projects

Apply this step only if the file `ios/App/CapApp-SPM/Package.swift` exists. Skip it for CocoaPods projects.

### 6a: Capacitor now builds from node_modules

In Capacitor 8, `ios/App/CapApp-SPM/Package.swift` loaded Capacitor as a prebuilt binary from the `capacitor-swift-pm` repository. In Capacitor 9 it points at the installed `@capacitor/ios` npm package, and Xcode compiles Capacitor from source:

```diff
     dependencies: [
-        .package(url: "https://github.com/ionic-team/capacitor-swift-pm.git", exact: "8.6.2")
+        .package(name: "capacitor-ios", path: "../../../node_modules/@capacitor/ios")
     ],
```

Do **not** edit this file by hand. `npx cap sync` in Step 10 regenerates it. The CLI writes the line, and the name in it can differ between Capacitor 9 releases. The consequences are:

- `npm install` and `npx cap sync ios` must run before Xcode resolves the packages. A CI pipeline needs both commands before `xcodebuild`.
- The first build after the upgrade takes longer.

### 6b: Ignore Package.resolved

In `ios/App/CapApp-SPM/.gitignore`, add the line `/Package.resolved`. The position in the file does not matter. If the file does not exist, skip this entry.

```diff
 /Packages
+/Package.resolved
```

Check whether Git tracks the file `ios/App/CapApp-SPM/Package.resolved`:

```bash
git ls-files ios/App/CapApp-SPM/Package.resolved
```

If the command prints the path, stop tracking the file:

```bash
git rm --cached ios/App/CapApp-SPM/Package.resolved
```

Do not touch the lock file of Xcode in `ios/App/App.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/`. It is a different file.

### 6c: Remove debug.xcconfig and CAPACITOR_DEBUG

SPM projects that were created before Capacitor 9 have a file `ios/debug.xcconfig` that sets `CAPACITOR_DEBUG = true`, and a `CAPACITOR_DEBUG` key in `Info.plist`. Capacitor 9 no longer reads them. If the project has neither the file nor the key, skip this sub-step.

1. In `ios/App/App/Info.plist`, remove the key:

   ```diff
   -	<key>CAPACITOR_DEBUG</key>
   -	<string>$(CAPACITOR_DEBUG)</string>
   ```

2. Read `ios/debug.xcconfig`.

   - If the file holds other settings than `CAPACITOR_DEBUG = true`, keep the file and delete only the line `CAPACITOR_DEBUG = true`. Skip number 3.
   - If the file holds only `CAPACITOR_DEBUG = true`, continue with number 3.

3. In `ios/App/App.xcodeproj/project.pbxproj`, delete **every** line that contains the exact text `/* debug.xcconfig */`. These are the two `baseConfigurationReference` lines, the `PBXFileReference` line and the entry in the `children` list of a `PBXGroup`. Do not search for `debug.xcconfig` alone. That text also matches other files, for example `Pods-App.debug.xcconfig`, and their lines must stay:

   ```diff
   -		958DCC722DB07C7200EA8C5F /* debug.xcconfig */ = {isa = PBXFileReference; lastKnownFileType = text.xcconfig; name = debug.xcconfig; path = ../debug.xcconfig; sourceTree = SOURCE_ROOT; };
   ```

   ```diff
   -				958DCC722DB07C7200EA8C5F /* debug.xcconfig */,
   ```

   ```diff
   -			baseConfigurationReference = 958DCC722DB07C7200EA8C5F /* debug.xcconfig */;
   ```

   The ID and the attributes in the project can differ from the ones shown. Then delete the file:

   ```bash
   rm ios/debug.xcconfig
   ```

Web inspection stays on in debug builds. The option `ios.webContentsDebuggingEnabled` in the Capacitor config file still overrides it. If code or build settings of the app read `CAPACITOR_DEBUG`, change them to check the `DEBUG` compilation condition.

## Step 7: Adopt the SwiftUI Entry Point

Capacitor 9 starts an iOS app from a SwiftUI `App` struct. Every app needs this change. The steps are the same for SPM and CocoaPods projects.

| File in `ios/App/App/` | Change |
| ---------------------- | ------ |
| `App.swift` | New. Holds `@main`. |
| `CapacitorView.swift` | New. Makes `CAPBridgeViewController` available to SwiftUI. |
| `SceneDelegate.swift` | Emptied. Only the class declaration stays, plus per-scene code of the app that 7c keeps. |
| `AppDelegate.swift` | No `@main`, no `window`, no URL methods. One new method. |
| `Info.plist` | Scene manifest reduced, `UIMainStoryboardFile` removed. |
| `Base.lproj/Main.storyboard` | Deleted. |

Before the first edit, read `AppDelegate.swift`, `SceneDelegate.swift`, `Info.plist` and `Base.lproj/Main.storyboard`.

If `Info.plist` has the key `UISceneDelegateClassName` and the class name after the last dot of its value is not `SceneDelegate`, the app has its own scene delegate class. The value of the Capacitor template is `$(PRODUCT_MODULE_NAME).SceneDelegate`. Stop and ask the user. That delegate must be ported first.

Then write down all code that is not part of the Capacitor template:

- A `UIWindow` that the app creates or configures itself.
- A custom subclass of `CAPBridgeViewController`. Look for `rootViewController =` in `SceneDelegate.swift` and for a `customClass` attribute with a value other than `CAPBridgeViewController` in `Main.storyboard`.
- Custom code in `application(_:open:options:)` or `application(_:continue:restorationHandler:)` in `AppDelegate.swift`.
- Custom code in `scene(_:willConnectTo:options:)`, `scene(_:openURLContexts:)` or `scene(_:continue:)` in `SceneDelegate.swift`. Code is custom when it does more than call `SceneDelegateProxy.shared` and create the window.

If such code exists, keep it and move it as described in the sub-steps. If it is not clear where the code belongs, stop and ask the user.

### 7a: Add App.swift

Create `ios/App/App/App.swift`:

```swift
import SwiftUI
import Capacitor

@main
struct CapacitorApp: App {
    @UIApplicationDelegateAdaptor(AppDelegate.self) var appDelegate

    var body: some Scene {
        WindowGroup {
            CapacitorView()
                .ignoresSafeArea()
                .onOpenURL { url in
                    SceneDelegateProxy.shared.handle(openURL: url)
                }
                .onContinueUserActivity(NSUserActivityTypeBrowsingWeb) { activity in
                    SceneDelegateProxy.shared.handle(userActivity: activity)
                }
        }
    }
}
```

If the app had custom URL handling in `AppDelegate.application(_:open:options:)` or in `SceneDelegate.scene(_:openURLContexts:)`, put it into the `.onOpenURL` closure, before the `SceneDelegateProxy` call. Put custom universal link handling into the `.onContinueUserActivity` closure in the same way:

```diff
                 .onOpenURL { url in
+                    MyRouter.handle(url)
                     SceneDelegateProxy.shared.handle(openURL: url)
                 }
```

One kind of line is the exception. Never move a check with `Auth.auth().canHandle` into `.onOpenURL`. The check belongs to the `@capacitor-firebase/authentication` plugin. Version 9 of that plugin is the version for Capacitor 9, and it handles URL opens itself. Delete the check instead: the `if` block or the `for` block that holds it, and the line `import FirebaseAuth` if no other code of the file uses it. Keep the other lines of the method as they are. The rule is in the `capacitor-plugins` skill, file `references/firebase-authentication.md`, section "URL opens".

### 7b: Add CapacitorView.swift

Create `ios/App/App/CapacitorView.swift`:

```swift
import SwiftUI
import Capacitor

public struct CapacitorView: UIViewControllerRepresentable {
    public func makeUIViewController(context: Context) -> CAPBridgeViewController {
        CAPBridgeViewController()
    }

    public func updateUIViewController(_ vc: CAPBridgeViewController, context: Context) {}
}
```

If the app uses a subclass of `CAPBridgeViewController`, return an instance of the subclass from `makeUIViewController(context:)`.

### 7c: Empty out SceneDelegate.swift

Replace the whole content of `ios/App/App/SceneDelegate.swift` with the content below. If the file does not exist, create it with this content.

```swift
import UIKit

class SceneDelegate: UIResponder, UIWindowSceneDelegate {}
```

The class must exist even though it is empty. `AppDelegate.swift` names it as the delegate class of the scene.

Do **not** keep or add `scene(_:openURLContexts:)` or `scene(_:continue:)` in this class. A scene delegate that implements the URL or activity methods takes the links away from `.onOpenURL` and `.onContinueUserActivity` in `App.swift`, and links stop reaching the app.

Remove the old body of `scene(_:willConnectTo:options:)` as well: the window setup and the call of `SceneDelegateProxy`. Both moved to `App.swift`. Remove the property `var window: UIWindow?`.

If the old file has other per-scene UIKit methods with code of the app, keep these methods in the class. This also holds for code in `scene(_:willConnectTo:options:)` that reads something other than a URL or a user activity, for example a shortcut item that a plugin asks for. Keep the method with only that code.

### 7d: Rework AppDelegate.swift

A Capacitor 8 project has one of three forms of `ios/App/App/AppDelegate.swift`:

- The file of the Swift Package Manager template.
- The file of the CocoaPods template. It also has the methods `application(_:open:options:)` and `application(_:continue:restorationHandler:)`, and it writes the `UISceneConfiguration(...)` call on one line.
- An older file that got the method `application(_:configurationForConnecting:options:)` from `upgrade-v8-to-v8-5.md`. There the method sits right below `var window: UIWindow?`, above `application(_:didFinishLaunchingWithOptions:)`.

The order of the methods, the comments and the line breaks differ between the forms. So find each part by the text that is named below. Do not rely on its position or on a fixed block of lines.

Apply these changes to `ios/App/App/AppDelegate.swift`:

1. Find the line `@UIApplicationMain` or `@main` above `class AppDelegate`. Delete it. Do not replace it. `@main` now belongs to `App.swift`. Two entry points do not compile.
2. In the line that starts with `class AppDelegate:`, replace `UIResponder` with `NSObject`. Keep all other names in that line.
3. Delete the line `var window: UIWindow?`.
4. Search the file for `configurationForConnecting`. If the text occurs, delete the whole method that contains it, from its line `func application(` to the closing brace of the method. Put the method `application(_:configurationForConnecting:options:)` of the target file below in its place. The new method passes `name: nil` instead of `name: "Default Configuration"`. If the text does not occur, add the method of the target file to the class. If the old method does more than create the configuration, set `delegateClass` to `SceneDelegate.self` and return the configuration, stop and ask the user.
5. Search the file for `supportedInterfaceOrientationsFor`. If the text does not occur, add the method `application(_:supportedInterfaceOrientationsFor:)` of the target file to the class. Without it an orientation that was locked with `ScreenOrientation.lock()` holds only until the device rotates. If the class already has this method with code of the app, keep that code and add the call to `ApplicationDelegateProxy` to it.
6. Keep `import Capacitor`.
7. Handle the other methods of the old template as described below the target file.

This is the target file. It is the `AppDelegate.swift` of the Capacitor 9 app template:

```swift
import UIKit
import Capacitor

class AppDelegate: NSObject, UIApplicationDelegate {
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        return true
    }

    func application(
        _ application: UIApplication,
        configurationForConnecting connectingSceneSession: UISceneSession,
        options: UIScene.ConnectionOptions
    ) -> UISceneConfiguration {
        let configuration = UISceneConfiguration(name: nil, sessionRole: connectingSceneSession.role)
        configuration.delegateClass = SceneDelegate.self
        return configuration
    }

    func application(
        _ application: UIApplication,
        supportedInterfaceOrientationsFor window: UIWindow?
    ) -> UIInterfaceOrientationMask {
        ApplicationDelegateProxy.shared.application(application, supportedInterfaceOrientationsFor: window)
    }
}
```

Then handle the other methods of the old template:

- `application(_:open:options:)` and `application(_:continue:restorationHandler:)`: iOS no longer calls them. If the body holds only comments and the line `return ApplicationDelegateProxy.shared.application(...)`, delete the method. If it holds code of the app, move that code into `App.swift` (Step 7a) first, then delete the method. A check with `Auth.auth().canHandle` is not moved. Step 7a has the exception.
- `applicationWillResignActive`, `applicationDidEnterBackground`, `applicationWillEnterForeground` and `applicationDidBecomeActive`: iOS no longer calls them. If the body is empty or holds only comments, delete the method. If it holds code of the app, do not delete that code. Tell the user that the method is no longer called and ask where the code should go.
- `applicationWillTerminate`: If the body is empty or holds only comments, delete the method. If it holds code of the app, keep the method and tell the user to check that this code still runs.

Keep all other code of the app in `application(_:didFinishLaunchingWithOptions:)` and all remote notification methods (push token registration and delivery). They keep working.

Last, compare `AppDelegate.swift` with the target file. If the old file held no code of the app, the result has the same class line and the same three methods, and no other method. Blank lines and comments can differ. If the old file held code of the app, the result has that code in addition.

### 7e: Update Info.plist

In `ios/App/App/Info.plist`, reduce `UIApplicationSceneManifest` to one key. Remove the whole `UISceneConfigurations` entry with everything inside it:

```diff
 	<key>UIApplicationSceneManifest</key>
 	<dict>
 		<key>UIApplicationSupportsMultipleScenes</key>
 		<false/>
-		<key>UISceneConfigurations</key>
-		<dict>
-			<key>UIWindowSceneSessionRoleApplication</key>
-			<array>
-				<dict>
-					<key>UISceneConfigurationName</key>
-					<string>Default Configuration</string>
-					<key>UISceneDelegateClassName</key>
-					<string>$(PRODUCT_MODULE_NAME).SceneDelegate</string>
-					<key>UISceneStoryboardFile</key>
-					<string>Main</string>
-				</dict>
-			</array>
-		</dict>
 	</dict>
```

The key `UISceneStoryboardFile` and its value are not in every project. The indentation in the project can differ from the one shown.

Remove `UIMainStoryboardFile` if it exists:

```diff
-	<key>UIMainStoryboardFile</key>
-	<string>Main</string>
```

Do **not** remove `UILaunchStoryboardName`. iOS still requires the launch storyboard.

### 7f: Delete Main.storyboard

```bash
rm ios/App/App/Base.lproj/Main.storyboard
```

Do **not** delete `ios/App/App/Base.lproj/LaunchScreen.storyboard`.

Then remove the references from `ios/App/App.xcodeproj/project.pbxproj`. Keep this order. Do not delete lines that contain `LaunchScreen.storyboard`.

1. Delete the whole `PBXVariantGroup` block of `Main.storyboard` first. The block starts at the line that ends with `/* Main.storyboard */ = {` and ends at the next line `};`. Most lines inside the block do not contain `Main.storyboard`. If the first line is deleted before the rest, the rest of the block is hard to find.

   ```diff
   -		504EC30B1FED79650016851F /* Main.storyboard */ = {
   -			isa = PBXVariantGroup;
   -			children = (
   -				504EC30C1FED79650016851F /* Base */,
   -			);
   -			name = Main.storyboard;
   -			sourceTree = "<group>";
   -		};
   ```

2. Then delete **every** line that still contains `Main.storyboard`. In a project from the Capacitor template these are four lines:

   ```diff
   -		504EC30D1FED79650016851F /* Main.storyboard in Resources */ = {isa = PBXBuildFile; fileRef = 504EC30B1FED79650016851F /* Main.storyboard */; };
   ```

   ```diff
   -		504EC30C1FED79650016851F /* Base */ = {isa = PBXFileReference; lastKnownFileType = file.storyboard; name = Base; path = Base.lproj/Main.storyboard; sourceTree = "<group>"; };
   ```

   ```diff
   -				504EC30B1FED79650016851F /* Main.storyboard */,
   ```

   ```diff
   -				504EC30D1FED79650016851F /* Main.storyboard in Resources */,
   ```

The IDs in the project can differ from the ones shown. After the edit, the string `Main.storyboard` must not occur in `project.pbxproj`.

### 7g: Register the new files in the Xcode project

`App.swift` and `CapacitorView.swift` must be part of the `App` target. Edit `ios/App/App.xcodeproj/project.pbxproj`. Each file needs four entries. Each entry sits next to the matching entry of `AppDelegate.swift`.

First confirm that none of these IDs occurs in `project.pbxproj`: `9575E844302683A6004C1ED7`, `9575E845302683A8004C1ED7`, `9575E846302683BC004C1ED7`, `9575E847302683C1004C1ED7`. If one occurs, replace it in all diffs below with another 24-character uppercase hexadecimal string that does not occur in the file.

1. `PBXBuildFile` section:

   ```diff
    		504EC3081FED79650016851F /* AppDelegate.swift in Sources */ = {isa = PBXBuildFile; fileRef = 504EC3071FED79650016851F /* AppDelegate.swift */; };
   +		9575E845302683A8004C1ED7 /* App.swift in Sources */ = {isa = PBXBuildFile; fileRef = 9575E844302683A6004C1ED7 /* App.swift */; };
   +		9575E847302683C1004C1ED7 /* CapacitorView.swift in Sources */ = {isa = PBXBuildFile; fileRef = 9575E846302683BC004C1ED7 /* CapacitorView.swift */; };
   ```

2. `PBXFileReference` section:

   ```diff
    		504EC3071FED79650016851F /* AppDelegate.swift */ = {isa = PBXFileReference; lastKnownFileType = sourcecode.swift; path = AppDelegate.swift; sourceTree = "<group>"; };
   +		9575E844302683A6004C1ED7 /* App.swift */ = {isa = PBXFileReference; lastKnownFileType = sourcecode.swift; path = App.swift; sourceTree = "<group>"; };
   +		9575E846302683BC004C1ED7 /* CapacitorView.swift */ = {isa = PBXFileReference; lastKnownFileType = sourcecode.swift; path = CapacitorView.swift; sourceTree = "<group>"; };
   ```

3. `App` group. This is the `PBXGroup` whose `children` list holds `AppDelegate.swift`:

   ```diff
   +				9575E846302683BC004C1ED7 /* CapacitorView.swift */,
   +				9575E844302683A6004C1ED7 /* App.swift */,
    				504EC3071FED79650016851F /* AppDelegate.swift */,
   ```

4. `PBXSourcesBuildPhase` of the `App` target. This is the `files` list that holds `AppDelegate.swift in Sources`:

   ```diff
   +				9575E845302683A8004C1ED7 /* App.swift in Sources */,
    				504EC3081FED79650016851F /* AppDelegate.swift in Sources */,
   +				9575E847302683C1004C1ED7 /* CapacitorView.swift in Sources */,
   ```

The IDs of `AppDelegate.swift` in the project can differ from the ones shown. Keep the existing lines as they are and only add the new lines.

`SceneDelegate.swift` must also be part of the `App` target. Search `project.pbxproj` for `SceneDelegate.swift in Sources`. If the text does not occur, register the file as described in Step 6 of `upgrade-v8-to-v8-5.md`.

## Step 8: Handle Native Breaking Changes

### 8a: Android

Skip this sub-step if the folder `android/` does not exist.

#### Enable edge-to-edge in MainActivity

Skip this part if the Capacitor config file sets `plugins.SystemBars.insetsHandling` to `'disable'`.

The System Bars plugin needs edge-to-edge to apply the safe area insets. Find the Activity that extends `BridgeActivity`. Search `android/app/src/main/java` for `BridgeActivity`. The Activity is usually `android/app/src/main/java/<package-path>/MainActivity.java` or `MainActivity.kt`.

Java:

```diff
 package com.example.app;
 
+import android.os.Bundle;
+import androidx.activity.EdgeToEdge;
 import com.getcapacitor.BridgeActivity;
 
-public class MainActivity extends BridgeActivity {}
+public class MainActivity extends BridgeActivity {
+
+    @Override
+    protected void onCreate(Bundle savedInstanceState) {
+        super.onCreate(savedInstanceState);
+        EdgeToEdge.enable(this);
+    }
+}
```

Kotlin:

```diff
 package com.example.app
 
+import android.os.Bundle
+import androidx.activity.enableEdgeToEdge
 import com.getcapacitor.BridgeActivity
 
-class MainActivity : BridgeActivity()
+class MainActivity : BridgeActivity() {
+    override fun onCreate(savedInstanceState: Bundle?) {
+        super.onCreate(savedInstanceState)
+        enableEdgeToEdge()
+    }
+}
```

If the Activity already overrides `onCreate`, add only the imports and the call `EdgeToEdge.enable(this);` (Java) or `enableEdgeToEdge()` (Kotlin) right after `super.onCreate(...)`. If the Activity already enables edge-to-edge, change nothing.

#### Check local network access (Android 17)

Capacitor 9 apps target API 37 (Android 17). An app that targets API 37 needs the runtime permission `ACCESS_LOCAL_NETWORK` to connect to devices on the local network, such as a local server, a printer or a smart-home device. Connections to the internet are not affected.

If the code of the app does not talk to devices on the local network, change nothing. If it does, declare the permission in `android/app/src/main/AndroidManifest.xml`, inside the `<manifest>` tag, and request it at runtime before the first request:

```xml
<uses-permission android:name="android.permission.ACCESS_LOCAL_NETWORK" />
```

Capacitor has no plugin that requests this permission. See [Accessing Devices on the Local Network](https://capacitorjs.com/docs/v9/android/configuration#accessing-devices-on-the-local-network).

#### Removed Java APIs

Capacitor 9 removes the Java APIs that were deprecated in earlier major versions. If the app has custom native Android code or local plugins, check them against the table of removed Android APIs in the `capacitor-plugin-upgrades` skill, file `references/upgrade-v8-to-v9.md`, or the [official list](https://capacitorjs.com/docs/v9/updating/plugins/9-0#android).

### 8b: iOS

Skip this sub-step if the folder `ios/` does not exist.

Search `ios/App/` and the native code of local plugins for these patterns:

| Pattern | Action |
| ------- | ------ |
| A `UIWindow` that is created or configured outside `App.swift`. Search for `UIWindow(` and ignore the files that Step 7 wrote | The SwiftUI `App` struct owns the window. Move root view controller changes into `CapacitorView.swift` and window changes into the scene body in `App.swift`. |
| `UIApplication.shared.applicationState` | Read the `activationState` of the window scene instead. |
| `tmpWindow` or `TmpViewController` | Both were removed in Capacitor 8.5. Use the `viewController` of the bridge to present screens. |
| `CAPBridge.handleOpenUrl`, `CAPBridge.handleContinueActivity` or other `CAPBridge.` calls | The `CAPBridge` class was removed. See the table of removed iOS APIs in the `capacitor-plugin-upgrades` skill, file `references/upgrade-v8-to-v9.md`, or the [official list](https://capacitorjs.com/docs/v9/updating/plugins/9-0#ios). |

Capacitor 9 also removes the other Swift and Objective-C APIs that were deprecated in earlier major versions. Check custom native iOS code and local plugins against the same list.

### 8c: Capacitor CLI

The live reload options of `npx cap run` were merged into one option. `--live-reload`, `-l`, `--host`, `--port` and `--https` no longer exist. Pass the full URL of the dev server with `--url`. Search the `scripts` in `package.json` and the CI files of the project for `cap run` commands with the old options and update them:

```diff
-npx cap run android -l --host 192.168.1.181 --port 5173
+npx cap run android --url http://192.168.1.181:5173
```

## Step 9: Update Official Plugins

Update all official Capacitor plugins to v9:

```bash
npm i @capacitor/app@9 @capacitor/haptics@9 @capacitor/keyboard@9 @capacitor/status-bar@9
```

Repeat for all `@capacitor/*` plugins used in the project. Always name the version. Do not use the `latest` tag and do not leave the version out. Both can install a plugin version for a newer Capacitor major version.

These official plugins have their own version numbers and no major version `9`. Install the major version of the table, for example `npm i @capacitor/inappbrowser@5`:

| Package | Major version for Capacitor 9 |
| ------- | ----------------------------- |
| `@capacitor/background-runner` | `4` |
| `@capacitor/barcode-scanner` | `4` |
| `@capacitor/calendar` | `2` |
| `@capacitor/contacts` | `2` |
| `@capacitor/file-transfer` | `3` |
| `@capacitor/file-viewer` | `3` |
| `@capacitor/health-fitness` | `2` |
| `@capacitor/inappbrowser` | `5` |
| `@capacitor/privacy-screen` | `3` |

If `npm i <package>@9` fails with `ETARGET` for a package that is not in the table, list the versions with `npm view <package> versions` and read the peer dependency of a version with `npm view <package>@<version> peerDependencies`. Install the version that the plugin documentation names for Capacitor 9. If the documentation does not name one, pick the newest version whose `@capacitor/core` peer dependency allows version 9 and name the exact version in the command, for example `npm i <package>@<version>`. If it is not clear which version is built for Capacitor 9, ask the user.

For plugins from other sources, read the plugin documentation for the version that supports Capacitor 9. The `capacitor-plugins` skill has a reference file for many plugins. To see which Capacitor versions the newest release of a plugin allows, run `npm view <package> peerDependencies`. If a plugin has no release for Capacitor 9 yet, tell the user which plugin it is. Leave the plugins of the scopes `@capawesome`, `@capawesome-team`, `@capacitor-firebase` and `@capacitor-mlkit` as they are in this step. Step 4 of `SKILL.md` upgrades them with `upgrade-v8-to-v9-plugins.md`, which has their breaking changes.

### Official Plugin Breaking Changes

#### Action Sheet

- `androidxMaterialVersion` updated to `1.14.0`.

#### Barcode Scanner

- `kotlinxCoroutinesVersion` updated to `1.11.0`.

#### Browser

- `androidxBrowserVersion` updated to `1.10.0`.

#### Camera

- `androidxExifInterfaceVersion` updated to `1.4.2`.
- `androidxMaterialVersion` updated to `1.14.0`.

#### Contacts

- No breaking change in the plugin. Google Play enforces limits for the contacts permissions on Android, which can require changes in the app. See the [Contacts plugin documentation](https://capacitorjs.com/docs/v9/apis/contacts#android).

#### Geolocation

- `playServicesLocationVersion` updated to `21.4.0`.
- `kotlinxCoroutinesVersion` updated to `1.11.0`.

#### Google Maps

- `kotlinxCoroutinesVersion` updated to `1.11.0`.
- `googleMapsPlayServicesVersion` updated to `20.1.0`.
- `googleMapsUtilsVersion` updated to `5.0.0`.
- `googleMapsKtxVersion` and `googleMapsUtilsKtxVersion` updated to `6.0.1`.

#### InAppBrowser

- Android only: plugin version 5.0.0 no longer declares `ACCESS_COARSE_LOCATION` and `ACCESS_FINE_LOCATION`. If web pages that are opened in the WebView of the InAppBrowser need the location, add the permissions to `android/app/src/main/AndroidManifest.xml`. If approximate location is enough, add only `ACCESS_COARSE_LOCATION`.
- `androidxBrowserVersion` updated to `1.10.0`.

#### Push Notifications

- The deprecated presentation option `alert` is no longer supported on iOS. Use `banner` and/or `list` in `plugins.PushNotifications.presentationOptions`.

#### Splash Screen

- The default of `launchFadeOutDuration` on Android changed from `200` to `0`. To keep the fade-out, set `launchFadeOutDuration: 200` under `plugins.SplashScreen` in the Capacitor config file.

#### System Bars

- The default of `insetsHandling` on Android changed from `'css'` to `'native'`. `'native'` no longer injects the CSS variables `--safe-area-inset-*` into the web view. Search the web code for `--safe-area-inset-`. If it is used, either change the CSS to the standard values `env(safe-area-inset-*)`, or set `plugins.SystemBars.insetsHandling` to `'css'` in the Capacitor config file to keep the old behavior.
- An unknown `insetsHandling` value now also falls back to `'native'`.
- Both `'native'` and `'css'` need edge-to-edge in `MainActivity` (Step 8a).

## Step 10: Sync and Test

```bash
npm install
npx cap sync
```

`npx cap sync` regenerates the native files that depend on the installed plugins, including `ios/App/CapApp-SPM/Package.swift` and the entries in `ios/App/Podfile`. If the command warns that a plugin `is built for Capacitor 8`, update that plugin (Step 9). For a plugin of the four scopes that Step 9 leaves alone, the warning goes away after Step 4 of `SKILL.md`.

If the folder `android/` exists, regenerate the Gradle wrapper JAR and the wrapper scripts for the version from Step 4c. Run the command from the project root. The parentheses run it in a subshell, so the shell stays in the project root:

```bash
(cd android && ./gradlew wrapper --gradle-version 9.8.2 --distribution-type all)
```

The command configures the Android project, so it can fail inside a plugin of the four scopes that is still on its version for Capacitor 8. If Step 4 of `SKILL.md` applies and the error names such a plugin, go on. Run the command again after that step.

Build and run on both platforms to verify:

```bash
npx cap run android --target <android-target-id>
npx cap run ios --target <ios-target-id>
```

Get the target IDs with `npx cap run android --list` and `npx cap run ios --list`. Without `--target` the CLI asks for a device in the terminal when more than one is available.

If R8 is on (Step 4g), compile an Android release build to see whether R8 reports missing classes. Run the command from the project root:

```bash
(cd android && ./gradlew assembleRelease)
```

Confirm these points on iOS. Ask the user to check the ones that need a person:

- The project builds with Xcode 27 without a duplicate entry point error.
- The app launches and shows the web app.
- Sending the app to the background and bringing it back fires the JavaScript `pause` and `resume` events.
- If the app locks the screen orientation: after `ScreenOrientation.lock()`, the app stays in the locked orientation when the device rotates.
- If the app has a custom URL scheme: a link opens the app when the app was closed and when the app was running. Check the `appUrlOpen` listener and `App.getLaunchUrl()`.
- If the app uses universal links: a link opens the app and the right screen, when the app was closed and when the app was running.

## Error Handling

* If the iOS build fails with a duplicate entry point error, or with an error about `@UIApplicationMain`, `AppDelegate.swift` still has `@main` or `@UIApplicationMain`. Remove the attribute (Step 7d).
* If the iOS build fails with `Cannot find 'CapacitorView' in scope`, a Swift file is not part of the `App` target. Check all four entries of each file in `project.pbxproj` (Step 7g).
* If Xcode cannot open the project, `project.pbxproj` is damaged. Restore the file from version control and repeat Steps 5a, 6c, 7f and 7g. Add or delete whole lines and whole blocks only.
* If Xcode fails to resolve the Swift packages, run `npm install` and `npx cap sync ios` first. If it still fails, reset the package caches as described in the [SPM troubleshooting section](https://capacitorjs.com/docs/v9/ios/spm#troubleshooting).
* If links no longer reach the app on iOS, `SceneDelegate.swift` still implements `scene(_:openURLContexts:)` or `scene(_:continue:)`. Remove both methods (Step 7c).
* If the Gradle build fails with `Could not get unknown property 'cdvPluginPostBuildExtras'`, the fixed Cordova references are still in place (Step 4k).
* If the Gradle build fails with a duplicate plugin or duplicate class error, a `build.gradle` file still applies `kotlin-android` or depends on an old `core-ktx` (Steps 4i and 4j). The file can belong to an old plugin in `node_modules`. In that case update the plugin. A plugin of the four scopes that Step 9 leaves alone is updated in Step 4 of `SKILL.md`.
* If the Gradle build fails at configuration time with an error about `proguard-android.txt` or `jcenter()`, apply Steps 4f and 4j. The file can belong to an old plugin in `node_modules`. In that case update the plugin. A plugin of the four scopes that Step 9 leaves alone is updated in Step 4 of `SKILL.md`.
* If the user ran the AGP Upgrade Assistant of Android Studio and the Gradle build fails after it, the assistant wrote flags into `android/gradle.properties`. Remove them (Step 4d).
* If a feature works in the debug build and fails in the Android release build, R8 removed code that is still in use. See [Using R8](https://capacitorjs.com/docs/v9/android/troubleshooting#using-r8), or set `minifyEnabled false` (Step 4g).
* If the web view on Android 17 shows `net::ERR_LOCAL_NETWORK_PERMISSION_MISSING` during live reload, start the app with `npx cap run android --url <dev-server-url> --target <android-target-id>`. The CLI then grants the local network permission with `adb`. See [Live Reload on Android 17](https://capacitorjs.com/docs/v9/guides/live-reload#live-reload-on-android-17).
* If npm 12 is installed and `npx cap sync` or a build fails after `npm install`, npm may have blocked install scripts of dependencies. Run `npx cap doctor` to list the blocked packages. Approve each one with `npm install-scripts approve <package>`, then run `npm rebuild` and `npx cap sync`.

# Upgrade: Capacitor 7 → 8

> **Note:** Do not run `npx cap migrate`. Apply all steps below by hand, so that every change is visible and uses the version of this step.

## Step 1: Update Capacitor Dependencies

Update all `@capacitor/*` packages to v8:

```bash
npm i @capacitor/core@8
npm i -D @capacitor/cli@8
npm i @capacitor/android@8 @capacitor/ios@8
```

Always name the version `8` in these commands. It installs the newest Capacitor 8 release. Do not use the `latest` tag and do not leave the version out. Both can install a newer major version than this step covers.

Confirm the result:

```bash
npm ls @capacitor/core @capacitor/cli
```

Both packages must show a version that starts with `8.`.

Update any official Capacitor plugins to their latest v8 versions as well (see Step 7).

Capacitor 8 requires Node.js 22 or later, Xcode 26.0 or later and Android Studio Otter 2025.2.1 or later.

## Step 2: Update Android Project Variables

Open `android/variables.gradle` and update to the following minimum values:

```groovy
minSdkVersion = 24
compileSdkVersion = 36
targetSdkVersion = 36
androidxActivityVersion = '1.11.0'
androidxAppCompatVersion = '1.7.1'
androidxCoordinatorLayoutVersion = '1.3.0'
androidxCoreVersion = '1.17.0'
androidxFragmentVersion = '1.8.9'
coreSplashScreenVersion = '1.2.0'
androidxWebkitVersion = '1.14.0'
junitVersion = '4.13.2'
androidxJunitVersion = '1.3.0'
androidxEspressoCoreVersion = '3.7.0'
cordovaAndroidVersion = '14.0.1'
```

## Step 3: Update Android Gradle Configuration

### 3a: Update Gradle plugin to 8.13.0

In `android/build.gradle`, update the Android Gradle plugin:

```diff
 dependencies {
-    classpath 'com.android.tools.build:gradle:8.7.2'
+    classpath 'com.android.tools.build:gradle:8.13.0'
 }
```

### 3b: Update Google Services plugin (if used)

```diff
 dependencies {
-    classpath 'com.google.gms:google-services:4.4.2'
+    classpath 'com.google.gms:google-services:4.4.4'
 }
```

### 3c: Update Gradle wrapper to 8.14.3

In `android/gradle/wrapper/gradle-wrapper.properties`:

```diff
-distributionUrl=https\://services.gradle.org/distributions/gradle-8.11.1-all.zip
+distributionUrl=https\://services.gradle.org/distributions/gradle-8.14.3-all.zip
```

### 3d: Replace deprecated Gradle property syntax

Gradle has deprecated space-assignment syntax. Replace with `=` assignment in `android/app/build.gradle`:

```diff
 android {
-    namespace "com.getcapacitor.myapp"
-    compileSdk rootProject.ext.compileSdkVersion
+    namespace = "com.getcapacitor.myapp"
+    compileSdk = rootProject.ext.compileSdkVersion
     defaultConfig {
         aaptOptions {
-            ignoreAssetsPattern '!.svn:!.git:!.ds_store:!*.scc:.*:!CVS:!thumbs.db:!picasa.ini:!*~'
+            ignoreAssetsPattern = '!.svn:!.git:!.ds_store:!*.scc:.*:!CVS:!thumbs.db:!picasa.ini:!*~'
         }
     }
 }
```

### 3e: Update Kotlin version (if used)

If the project uses Kotlin, update `kotlin_version` to `'2.2.20'`.

### 3f: Add density to configChanges

In `android/app/src/main/AndroidManifest.xml`, add `density` to the activity's `configChanges`:

```diff
-android:configChanges="orientation|keyboardHidden|keyboard|screenSize|locale|smallestScreenSize|screenLayout|uiMode|navigation"
+android:configChanges="orientation|keyboardHidden|keyboard|screenSize|locale|smallestScreenSize|screenLayout|uiMode|navigation|density"
```

## Step 4: Update iOS Configuration

### 4a: Raise iOS deployment target to 15.0

In `ios/App/App.xcodeproj/project.pbxproj`, update **all** occurrences of `IPHONEOS_DEPLOYMENT_TARGET` from `14.0` to `15.0`:

```diff
-IPHONEOS_DEPLOYMENT_TARGET = 14.0;
+IPHONEOS_DEPLOYMENT_TARGET = 15.0;
```

There are typically 4 occurrences (Debug and Release for both the project and the app target). Update all of them.

### 4b: Update Podfile (if using CocoaPods)

In `ios/App/Podfile`:

```diff
-platform :ios, '14.0'
+platform :ios, '15.0'
```

## Step 5: Handle Capacitor Config Breaking Changes

- `android.adjustMarginsForEdgeToEdge` has been removed. Delete the option from the Capacitor config file. Edge-to-edge insets are now handled by the System Bars plugin. This plugin is bundled with `@capacitor/core`, so there is no package to install. Import it with `import { SystemBars } from '@capacitor/core';` and configure it under `plugins.SystemBars` in the Capacitor config file. In the web code, use the CSS values `env(safe-area-inset-*)` for the insets. See the [System Bars documentation for Capacitor 8](https://capacitorjs.com/docs/v8/apis/system-bars).
- `appendUserAgent` on iOS: a bug that appended two whitespaces has been fixed. If the previous behavior is needed, add an extra whitespace on `ios.appendUserAgent` (not on root `appendUserAgent`).

## Step 6: Handle Native Breaking Changes

### 6a: Android

`bridge_layout_main.xml` has been removed. If referenced anywhere, use `capacitor_bridge_layout_main.xml` instead.

### 6b: iOS

Capacitor now emits the `CAPBridgeViewController` notifications for `viewDidAppear` and `viewWillTransition` itself. If the app has a `CAPBridgeViewController` extension that emits these events, remove the extension.

### 6c: Capacitor CLI

The Capacitor CLI now creates new iOS projects with Swift Package Manager (SPM) by default. Existing apps are not changed. If the `ios` folder is deleted and added again, `npx cap add ios` creates an SPM project. To get a CocoaPods project, run `npx cap add ios --packagemanager CocoaPods`.

## Step 7: Update Official Plugins

Update all official Capacitor plugins to v8:

```bash
npm i @capacitor/app@8 @capacitor/haptics@8 @capacitor/keyboard@8 @capacitor/status-bar@8
```

Repeat for all `@capacitor/*` plugins used in the project. Always name the version `8`. Do not use the `latest` tag and do not leave the version out. Both can install a plugin version for a newer Capacitor major version.

A few official plugins have their own version numbers and no major version `8`. If `npm i <package>@8` fails with `ETARGET`, list the versions with `npm view <package> versions` and read the peer dependency of a version with `npm view <package>@<version> peerDependencies`. Install the version that the plugin documentation names for Capacitor 8. If the documentation does not name one, pick the newest version whose `@capacitor/core` peer dependency allows version 8 and name the exact version in the command, for example `npm i <package>@<version>`. If it is not clear which version is built for Capacitor 8, ask the user.

### Official Plugin Breaking Changes

#### Action Sheet

- `androidxMaterialVersion` updated to `1.13.0`.

#### Barcode Scanner

- `scanOrientation` has no effect on large screens (tablets) on Android 16+. Opt-out temporarily by adding to `AndroidManifest.xml` inside `<application>` or `<activity>`:
  ```xml
  <property android:name="android.window.PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY" android:value="true" />
  ```
  This opt-out will stop working on Android 17. Regular phones are unaffected.

#### Browser

- `androidxBrowserVersion` updated to `1.9.0`.

#### Camera

- `androidxExifInterfaceVersion` updated to `1.4.1`.
- `androidxMaterialVersion` updated to `1.13.0`.

#### Geolocation

- `kotlinxCoroutinesVersion` updated to `1.10.2`.
- `timeout` now applies to all requests on Android and iOS (previously only web and `getCurrentPosition` on Android). Increase `timeout` if experiencing timeouts. For `watchPosition` on Android, use the new `interval` parameter.

#### Google Maps

- `googleMapsPlayServicesVersion` updated to `19.2.0`.
- `googleMapsUtilsVersion` updated to `3.19.1`.
- `googleMapsKtxVersion` updated to `5.2.1`.
- `googleMapsUtilsKtxVersion` updated to `5.2.1`.
- `kotlinxCoroutinesVersion` updated to `1.10.2`.
- `androidxCoreKTXVersion` updated to `1.17.0`.
- `kotlin_version` updated to `2.2.20`.

#### Push Notifications

- `firebaseMessagingVersion` updated to `25.0.1`.

#### Screen Orientation

- `lock` method has no effect on large screens (tablets) on Android 16+. Same opt-out as Barcode Scanner applies.

#### Splash Screen

- `coreSplashScreenVersion` updated to `1.2.0`.

#### Status Bar

- `CAPNotifications.swift` and `CAPBridgeViewController.swift` that emitted `.capacitorViewDidAppear` and `.capacitorViewWillTransition` events have been removed. Listen for these events from `@capacitor/ios` instead.

## Step 8: Sync and Test

```bash
npx cap sync
```

Build and run on both platforms to verify:

```bash
npx cap run android --target <android-target-id>
npx cap run ios --target <ios-target-id>
```

Get the target IDs with `npx cap run android --list` and `npx cap run ios --list`. Without `--target` the CLI asks for a device in the terminal when more than one is available.

## Step 9: Adopt the iOS UIScene Lifecycle (Capacitor 8.5)

Capacitor 8.5 moved iOS apps to the UIScene lifecycle. The steps above do not change the iOS entry point files. If the folder `ios/` exists, continue with `upgrade-v8-to-v8-5.md`. The signal is the key `UIApplicationSceneManifest` in `ios/App/App/Info.plist`:

- If `Info.plist` has no key `UIApplicationSceneManifest`, the app is on the old lifecycle. Apply the whole file. This is required to build the app with Xcode 27 and before an upgrade to Capacitor 9.
- If the key exists, apply only the check for `UISceneStoryboardFile` in Step 4 of that file, then its Step 8.

Do **not** decide by the file `ios/App/App/SceneDelegate.swift`. It can exist while the manifest is missing. Step 1 of that file lists all cases.

## Error Handling

* If Android build fails after upgrade, run **Tools > AGP Upgrade Assistant** in Android Studio and select version `8.13.0`.
* If iOS build fails, verify the deployment target is set to 15.0 in both the Xcode project settings and the Podfile.
* If Gradle property syntax warnings appear, search all `.gradle` files for property assignments without `=` and update them.

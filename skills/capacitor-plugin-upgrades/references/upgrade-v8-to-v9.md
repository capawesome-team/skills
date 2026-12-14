# Upgrade: Capacitor Plugin 8 → 9

Source of all steps: the official guide [Updating plugins to 9.0](https://capacitorjs.com/docs/v9/updating/plugins/9-0).

Capacitor 9 requires Node.js 24 or later, Xcode 27 or later and Android Studio 2026.1.4 or later.

Check the Node.js version before Step 1:

```bash
node --version
```

If the major version is below 24, stop and tell the user to update Node.js. Do not run the migration tool first. Version 0.0.6 of the tool does not check the Node.js version itself. It changes `package.json` first, then deletes `node_modules` and `package-lock.json` and runs `npm install`. So an old Node.js is not caught before these changes.

## Step 1: Attempt Automated Upgrade

Run the official migration tool from the plugin's root directory:

```bash
npx --yes @capacitor/plugin-migration-v8-to-v9@0.0.6
```

Always name the exact version of the tool. Do not use the `latest` tag. The tool needs Node.js 24 or later.

The tool performs most of the file changes, not all of them. It does not change the native code of the plugin. After the tool has run, go through Steps 2 to 10 and check that each change is in place. Apply what is missing. Steps 7d, 8 and 10 always need a manual check.

Version 0.0.6 of the tool also makes changes that are not part of the steps below. Review them with `git status` and `git diff`:

- It deletes `node_modules` and `package-lock.json` in the plugin root and runs `npm install`.
- If `version` in `package.json` starts with `8.`, it sets the value to `9.0.0`. If the user does not want a new plugin version now, restore the old value.
- It updates development dependencies in `package.json`, for example Prettier, Rollup and TypeScript. If the plugin uses `@ionic/eslint-config`, it moves ESLint to version 10, adds the file `eslint.config.cjs` and removes `.eslintignore` and the old `.eslintrc` files.
- It renames `rollup.config.js` to `rollup.config.mjs` when `package.json` names that file.
- It sets `sourceCompatibility` and `targetCompatibility` in `android/build.gradle` to `JavaVersion.VERSION_21`.

If the tool fails, read its output. The tool can stop after it has changed some files. Apply the manual steps below for the parts that are missing.

## Step 2: Update Capacitor Dependencies

In `package.json`:

- Update `@capacitor/cli`, `@capacitor/core`, `@capacitor/android`, and `@capacitor/ios` in `devDependencies` to `>=9.0.0`. Update only the packages that the file lists.
- Update `@capacitor/core` in `peerDependencies` to `>=9.0.0`.

```bash
npm install
```

The migration tool writes `^9.0.0` into `devDependencies`. Both ranges install Capacitor 9. Do not change what the tool wrote.

## Step 3: Call `hasProperty()` on `rootProject`

Skip Steps 3 to 8 if the folder `android/` does not exist.

Gradle 9 deprecates the lookup of a property in a parent project. Gradle 10 turns it into an error. In `android/build.gradle`, replace **all** occurrences of `project.hasProperty(` with `rootProject.hasProperty(`:

```diff
 ext {
-    junitVersion = project.hasProperty('junitVersion') ? rootProject.ext.junitVersion : '4.13.2'
+    junitVersion = rootProject.hasProperty('junitVersion') ? rootProject.ext.junitVersion : '4.13.2'
 }
 
 android {
-    compileSdk = project.hasProperty('compileSdkVersion') ? rootProject.ext.compileSdkVersion : 36
+    compileSdk = rootProject.hasProperty('compileSdkVersion') ? rootProject.ext.compileSdkVersion : 36
     defaultConfig {
-        minSdkVersion project.hasProperty('minSdkVersion') ? rootProject.ext.minSdkVersion : 24
+        minSdkVersion rootProject.hasProperty('minSdkVersion') ? rootProject.ext.minSdkVersion : 24
     }
 }
```

Do not change occurrences that already start with `rootProject.`. The snippets in the rest of this file use the `rootProject` form.

## Step 4: Update Android SDK Targets

AGP 9 takes `targetSdkVersion` from `compileSdkVersion` when it is not set. In a library module it has no effect at runtime. In the plugin's `android/build.gradle`, remove the `targetSdkVersion` line and update the two other values:

```diff
 android {
-    compileSdk = rootProject.hasProperty('compileSdkVersion') ? rootProject.ext.compileSdkVersion : 36
+    compileSdk = rootProject.hasProperty('compileSdkVersion') ? rootProject.ext.compileSdkVersion : 37
     defaultConfig {
-        minSdkVersion = rootProject.hasProperty('minSdkVersion') ? rootProject.ext.minSdkVersion : 24
+        minSdkVersion = rootProject.hasProperty('minSdkVersion') ? rootProject.ext.minSdkVersion : 26
-        targetSdkVersion = rootProject.hasProperty('targetSdkVersion') ? rootProject.ext.targetSdkVersion : 36
     }
 }
```

A line can be written without `=`, for example `minSdkVersion rootProject.hasProperty(...)`. Keep the form that the file has and change only the number.

Version 0.0.6 of the migration tool removes the `targetSdkVersion` line only when it is written without `=`. Check the file after the tool has run.

## Step 5: Update Android Plugin Variables

In `android/build.gradle`, update the `ext` block. Only add/update variables the plugin actually uses:

```diff
 ext {
     junitVersion = rootProject.hasProperty('junitVersion') ? rootProject.ext.junitVersion : '4.13.2'
-    androidxAppCompatVersion = rootProject.hasProperty('androidxAppCompatVersion') ? rootProject.ext.androidxAppCompatVersion : '1.7.1'
+    androidxAppCompatVersion = rootProject.hasProperty('androidxAppCompatVersion') ? rootProject.ext.androidxAppCompatVersion : '1.8.0'
     androidxJunitVersion = rootProject.hasProperty('androidxJunitVersion') ? rootProject.ext.androidxJunitVersion : '1.3.0'
     androidxEspressoCoreVersion = rootProject.hasProperty('androidxEspressoCoreVersion') ? rootProject.ext.androidxEspressoCoreVersion : '3.7.0'
 }
```

### Full Android Plugin Variable Reference (v9)

The following is the complete list of the official guide. Only add/update variables the plugin actually uses:

```groovy
ext {
    junitVersion = rootProject.hasProperty('junitVersion') ? rootProject.ext.junitVersion : '4.13.2'
    androidxAppCompatVersion = rootProject.hasProperty('androidxAppCompatVersion') ? rootProject.ext.androidxAppCompatVersion : '1.8.0'
    androidxJunitVersion = rootProject.hasProperty('androidxJunitVersion') ? rootProject.ext.androidxJunitVersion : '1.3.0'
    androidxEspressoCoreVersion = rootProject.hasProperty('androidxEspressoCoreVersion') ? rootProject.ext.androidxEspressoCoreVersion : '3.7.0'
    androidxActivityVersion = rootProject.hasProperty('androidxActivityVersion') ? rootProject.ext.androidxActivityVersion : '1.13.0'
    androidxCoordinatorLayoutVersion = rootProject.hasProperty('androidxCoordinatorLayoutVersion') ? rootProject.ext.androidxCoordinatorLayoutVersion : '1.3.0'
    androidxCoreVersion = rootProject.hasProperty('androidxCoreVersion') ? rootProject.ext.androidxCoreVersion : '1.19.1'
    androidxFragmentVersion = rootProject.hasProperty('androidxFragmentVersion') ? rootProject.ext.androidxFragmentVersion : '1.8.9'
    firebaseMessagingVersion = rootProject.hasProperty('firebaseMessagingVersion') ? rootProject.ext.firebaseMessagingVersion : '25.0.1'
    playServicesLocationVersion = rootProject.hasProperty('playServicesLocationVersion') ? rootProject.ext.playServicesLocationVersion : '21.4.0'
    androidxBrowserVersion = rootProject.hasProperty('androidxBrowserVersion') ? rootProject.ext.androidxBrowserVersion : '1.10.0'
    androidxMaterialVersion = rootProject.hasProperty('androidxMaterialVersion') ? rootProject.ext.androidxMaterialVersion : '1.14.0'
    androidxExifInterfaceVersion = rootProject.hasProperty('androidxExifInterfaceVersion') ? rootProject.ext.androidxExifInterfaceVersion : '1.4.2'
    coreSplashScreenVersion = rootProject.hasProperty('coreSplashScreenVersion') ? rootProject.ext.coreSplashScreenVersion : '1.2.0'
    androidxWebkitVersion = rootProject.hasProperty('androidxWebkitVersion') ? rootProject.ext.androidxWebkitVersion : '1.16.0'
    googleMapsPlayServicesVersion = rootProject.hasProperty('googleMapsPlayServicesVersion') ? rootProject.ext.googleMapsPlayServicesVersion : '20.1.0'
    googleMapsUtilsVersion = rootProject.hasProperty('googleMapsUtilsVersion') ? rootProject.ext.googleMapsUtilsVersion : '5.0.0'
    googleMapsKtxVersion = rootProject.hasProperty('googleMapsKtxVersion') ? rootProject.ext.googleMapsKtxVersion : '6.0.1'
    googleMapsUtilsKtxVersion = rootProject.hasProperty('googleMapsUtilsKtxVersion') ? rootProject.ext.googleMapsUtilsKtxVersion : '6.0.1'
    kotlinxCoroutinesVersion = rootProject.hasProperty('kotlinxCoroutinesVersion') ? rootProject.ext.kotlinxCoroutinesVersion : '1.11.0'
}
```

#### Version Changes from v8

| Variable                         | v8 Value  | v9 Value  |
| -------------------------------- | --------- | --------- |
| `androidxAppCompatVersion`       | `1.7.1`   | `1.8.0`   |
| `androidxActivityVersion`        | `1.11.0`  | `1.13.0`  |
| `androidxCoreVersion`            | `1.17.0`  | `1.19.1`  |
| `playServicesLocationVersion`    | `21.3.0`  | `21.4.0`  |
| `androidxBrowserVersion`         | `1.9.0`   | `1.10.0`  |
| `androidxMaterialVersion`        | `1.13.0`  | `1.14.0`  |
| `androidxExifInterfaceVersion`   | `1.4.1`   | `1.4.2`   |
| `androidxWebkitVersion`          | `1.14.0`  | `1.16.0`  |
| `googleMapsPlayServicesVersion`  | `19.2.0`  | `20.1.0`  |
| `googleMapsUtilsVersion`         | `3.19.1`  | `5.0.0`   |
| `googleMapsKtxVersion`           | `5.2.1`   | `6.0.1`   |
| `googleMapsUtilsKtxVersion`      | `5.2.1`   | `6.0.1`   |
| `kotlinxCoroutinesVersion`       | `1.10.2`  | `1.11.0`  |

If the file has a higher version for a variable than this list, keep the higher version. Version 0.0.6 of the migration tool writes `1.9.1` for `androidxFragmentVersion` and `1.17.1` for `androidxWebkitVersion`. These are the values of a Capacitor 9 app.

`googleMapsUtilsVersion` 5.0.0 has breaking changes in the Google Maps Utils API. If the plugin uses this library directly, check the [release notes](https://github.com/googlemaps/android-maps-utils/releases).

### Migrate core-ktx to core

`androidx.core:core` 1.19.1 includes everything from `core-ktx`. If the plugin depends on `core-ktx`, remove the variable `androidxCoreKTXVersion`, use `androidxCoreVersion` instead, and depend on `core`:

```diff
 dependencies {
-    implementation "androidx.core:core-ktx:$androidxCoreKTXVersion"
+    implementation "androidx.core:core:$androidxCoreVersion"
 }
```

## Step 6: Update Gradle Plugin and Wrapper

### 6a: Update Gradle plugin to 9.4.1

In `android/build.gradle`:

```diff
 dependencies {
-    classpath 'com.android.tools.build:gradle:8.13.0'
+    classpath 'com.android.tools.build:gradle:9.4.1'
 }
```

### 6b: Update Gradle wrapper to 9.8.2

In `android/gradle/wrapper/gradle-wrapper.properties`:

```diff
-distributionUrl=https\://services.gradle.org/distributions/gradle-8.14.3-all.zip
+distributionUrl=https\://services.gradle.org/distributions/gradle-9.8.2-all.zip
```

### 6c: Update Google Services plugin (if used)

In `android/build.gradle`, if the file has this line:

```diff
 dependencies {
     classpath 'com.android.tools.build:gradle:9.4.1'
-    classpath 'com.google.gms:google-services:4.4.4'
+    classpath 'com.google.gms:google-services:4.5.0'
 }
```

### 6d: Clean up gradle.properties

The AGP Upgrade Assistant of Android Studio writes flags into `android/gradle.properties` that keep the behavior of AGP 8. A Capacitor 9 plugin needs none of them. Two of them break the build: `android.builtInKotlin=false` and `android.sdk.defaultTargetSdkToCompileSdkIfUnset=false`. Remove every one of these lines that exists:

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

## Step 7: Apply the AGP 9 and Gradle 9 Changes

All changes of this step are in `android/build.gradle`.

### 7a: Rename the default ProGuard file

AGP 9 removed `proguard-android.txt`. A `build.gradle` that still names it fails at Gradle configuration time, even with `minifyEnabled false`:

```diff
 buildTypes {
     release {
         minifyEnabled false
-        proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
+        proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
     }
 }
```

### 7b: Remove the standalone Kotlin plugin (if used)

AGP 9 bundles the Kotlin Gradle plugin (Kotlin `2.2.10`). If the plugin applies `kotlin-android` (or `org.jetbrains.kotlin.android`) and declares its own `kotlin_version`, `kotlin-stdlib` or `kotlin-gradle-plugin`, remove these lines. Keeping them causes a duplicate plugin build failure:

```diff
 buildscript {
-    ext.kotlin_version = rootProject.hasProperty("kotlin_version") ? rootProject.ext.kotlin_version : '2.2.20'
     repositories {
         google()
         mavenCentral()
     }
     dependencies {
         classpath 'com.android.tools.build:gradle:9.4.1'
-        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"
     }
 }
-apply plugin: 'kotlin-android'
 
 dependencies {
-    implementation "org.jetbrains.kotlin:kotlin-stdlib:$kotlin_version"
 }
```

### 7c: Remove jcenter()

Gradle 9 removes the `jcenter()` repository helper. A `build.gradle` that still calls it fails at Gradle configuration time. Replace **all** occurrences:

```diff
 repositories {
     google()
-    jcenter()
+    mavenCentral()
 }
```

If `mavenCentral()` is already listed in the same block, only delete the `jcenter()` line.

Version 0.0.6 of the migration tool only deletes the `jcenter()` lines. After the tool has run, check that each `repositories` block lists `mavenCentral()`.

### 7d: Give the plugin a unique Android namespace

AGP 9 fails the build of an app when two library modules have the same `namespace`. Read the `namespace` value in `android/build.gradle`. If it is the default of the plugin generator (`com.mycompany.plugins.example`) or the namespace of a plugin that this plugin was forked from, tell the user. A new namespace changes the package of the generated `R` and `BuildConfig` classes, so ask the user before changing it.

## Step 8: Prepare the Plugin for R8

Capacitor 9 apps run R8 in release builds by default. Plugin code that R8 cannot see being used breaks in release builds. Check the plugin for:

- Classes or methods that are looked up by name, or created or called from native code (JNI).
- Gson models without `@SerializedName`, Gson below 2.11, or library classes like `kotlin.Pair` that are serialized to JSON.
- Dependencies that reference classes the plugin does not include. They fail the release build of the app with "Missing classes". Add the `-dontwarn` lines that R8 lists in the file `build/outputs/mapping/release/missing_rules.txt` of the app.
- Room below 2.7, WorkManager below 2.10, or firebase-components below 18.0.1. They need the rules in [Libraries with old keep rules](https://capacitorjs.com/docs/v9/android/troubleshooting#libraries-with-old-keep-rules).

Put the rules into `android/proguard-rules.pro`. If the plugin needs rules and the file does not exist, create it.

If the file `android/proguard-rules.pro` exists, ship it to apps. In `android/build.gradle`:

```diff
 defaultConfig {
+    consumerProguardFiles "proguard-rules.pro"
 }
```

In `package.json`:

```diff
 "files": [
+    "android/proguard-rules.pro",
```

If `files` already lists the whole folder `android/`, do not add the entry.

Keep the rules narrow. They apply to every app that uses the plugin. Do not add global options like `-dontobfuscate`. They fail the build of the app under AGP 9.

To test, build the release of the example app with `minifyEnabled true`, call each plugin method and compare the result with a debug build.

## Step 9: Update iOS Configuration

Skip this step if the folder `ios/` does not exist.

### 9a: Update CocoaPods podspec

In the plugin's `.podspec` file in the plugin root:

```diff
-s.ios.deployment_target = '15.0'
+s.ios.deployment_target = '16.0'
```

### 9b: Update Swift Package Manager (if SPM-compatible)

Apply this sub-step only if the file `Package.swift` exists in the plugin root.

In `Package.swift`:

```diff
-    platforms: [.iOS(.v15)],
+    platforms: [.iOS(.v16)],
```

Update the Capacitor SPM dependency. Capacitor 9 is a source based package in the Capacitor repository:

```diff
     dependencies: [
-        .package(url: "https://github.com/ionic-team/capacitor-swift-pm.git", from: "8.0.0")
+        .package(url: "https://github.com/ionic-team/capacitor.git", from: "9.0.0")
     ],
```

Update the package name of the `Capacitor` product, and remove the `Cordova` product. The Cordova layer is no longer part of every app:

```diff
             dependencies: [
-                .product(name: "Capacitor", package: "capacitor-swift-pm"),
-                .product(name: "Cordova", package: "capacitor-swift-pm")
+                .product(name: "Capacitor", package: "capacitor")
             ],
```

### 9c: Update plugins with the old structure

Apply this sub-step only if the file `ios/Podfile` exists in the plugin (old plugin structure with `ios/Plugin.xcodeproj`).

In `ios/Podfile`:

```diff
-platform :ios, '15.0'
+platform :ios, '16.0'
```

In `ios/Plugin.xcodeproj/project.pbxproj`, update **all** occurrences of the deployment target:

```diff
-IPHONEOS_DEPLOYMENT_TARGET = 15.0;
+IPHONEOS_DEPLOYMENT_TARGET = 16.0;
```

## Step 10: Handle Code Breaking Changes

Capacitor 9 removes the native APIs that were deprecated in earlier major versions. Search the plugin's native code for each removed name and replace it.

### 10a: Android

| Removed | Replacement |
| ------- | ----------- |
| `@NativePlugin` annotation | `@CapacitorPlugin` |
| `Plugin.saveCall(PluginCall)` | `Bridge.saveCall(PluginCall)` or `PluginCall.setKeepAlive(true)` |
| `Plugin.getSavedCall()` (no argument), `Plugin.savedLastCall` | `Bridge.getSavedCall(String)` |
| `Plugin.freeSavedCall()` | `PluginCall.release(Bridge)` |
| `Plugin.hasDefinedPermissions(String[])` | `Plugin.isPermissionDeclared(String)` |
| `Plugin.hasPermission(String)` | `Plugin.getPermissionState(String)`, `getPermissionStates()`, or `ActivityCompat.checkSelfPermission(Context, String)` |
| `Plugin.pluginRequestPermission(String, int)` | `Plugin.requestPermissionForAlias(...)` with `@PermissionCallback` |
| `Plugin.pluginRequestPermissions(String[], int)` | `Plugin.requestPermissionForAliases(...)` with `@PermissionCallback` |
| `Plugin.pluginRequestAllPermissions()` | `Plugin.requestAllPermissions(PluginCall, String)` with `@PermissionCallback` |
| `Plugin.startActivityForResult(PluginCall, Intent, int)` | `Plugin.startActivityForResult(PluginCall, Intent, String)` with `@ActivityCallback` |
| `Bridge.startActivityForPluginWithResult(PluginCall, Intent, int)` | `Plugin.startActivityForResult(PluginCall, Intent, String)` with `@ActivityCallback` |
| `CapConfig(AssetManager, JSONObject)` constructor | `CapConfig.loadDefault(Context)` to load from `capacitor.config.json`, or `CapConfig.Builder` for embedded use |
| `CapConfig.getObject(String)`, `getString(...)`, `getBoolean(...)`, `getInt(...)`, `getArray(...)` | The typed getters on `CapConfig` for main config values and the `PluginConfig` accessors for plugin config values |
| `PluginCall.save()` | `setKeepAlive(true)` |
| `PluginCall.isSaved()` | `isKeptAlive()` |
| `PluginCall.hasOption(String)` | Typed accessors (`getString(...)`, `getInt(...)`, etc.) |
| `PluginCall.isReleased()` | No replacement. The bridge manages released calls. |
| `Bridge.CAPACITOR_HTTPS_INTERCEPTOR_START` | `CAPACITOR_HTTP_INTERCEPTOR_START`. It handles all proxied requests. |
| `Plugin.getConfigValue(String)` | `getConfig()` and the typed accessors on `PluginConfig` |
| `MessageHandler(Bridge, WebView, Object)` constructor | `MessageHandler(Bridge, WebView)` |
| `WebViewLocalServer.PathHandler.getResponseHeaders()` | `buildDefaultResponseHeaders()` |

### 10b: iOS

The `CAPBridge` compatibility class was removed:

| Removed | Replacement |
| ------- | ----------- |
| `CAPBridge.statusBarTappedNotification` | `Notification.Name.capacitorStatusBarTapped` |
| `CAPBridge.getLastUrl()` | `ApplicationDelegateProxy.shared.lastURL` |
| `CAPBridge.handleOpenUrl(_:_:)` | `ApplicationDelegateProxy.shared.application(_:open:options:)` |
| `CAPBridge.handleContinueActivity(_:_:)` | `ApplicationDelegateProxy.shared.application(_:continue:restorationHandler:)` |
| `CAPBridge.handleAppBecameActive(_:)` | No replacement needed. It did nothing. |

Bridge (`CAPBridgeProtocol`) methods were removed:

| Removed | Replacement |
| ------- | ----------- |
| `getWebView()` | `webView` property |
| `isSimulator()` | `isSimEnvironment` property |
| `isDevMode()` | `isDevEnvironment` property |
| `getStatusBarVisible()`, `setStatusBarVisible(_:)` | `statusBarVisible` property |
| `getStatusBarStyle()`, `setStatusBarStyle(_:)` | `statusBarStyle` property |
| `setStatusBarAnimation(_:)` | `statusBarAnimation` property |
| `getUserInterfaceStyle()` | `userInterfaceStyle` property |
| `getLocalUrl()` | `config.localURL` |
| `getSavedCall(_:)` | `savedCall(withID:)` |
| `releaseCall(callbackId:)` | `releaseCall(withID:)` |
| `presentVC(_:animated:completion:)` | `viewController?.present(_:animated:completion:)` |
| `dismissVC(animated:completion:)` | `viewController?.dismiss(animated:completion:)` |
| `modulePrint(_:_:)` | `CAPLog.print(_:)` |

Other removals:

| Removed | Replacement |
| ------- | ----------- |
| `CAPNotifications` enum | `Notification.Name.capacitor*` constants (e.g. `Notification.Name.capacitorOpenURL`) |
| `PluginCallErrorData`, `PluginResultData` and `JSResultBody` typealiases | `PluginCallResultData` |
| `CAPPluginCall.hasOption(_:)` | Typed accessors (`getString(_:)`, `getInt(_:)`, etc.) |
| `JSDate.toString(_:)` | No replacement needed. Dates are mapped to strings during serialization. |
| `InstanceConfiguration.getPluginConfigValue(_:_:)` | `getPluginConfig(_:)` |
| `InstanceConfiguration.getValue(_:)`, `getString(_:)` | Direct property accessors on `InstanceConfiguration` |
| `CAPPlugin.getConfigValue(_:)` | `getConfig()` and the typed accessors on `PluginConfig` |
| `CAPFileManager.getPortablePath(host:uri:)` | `portablePath(fromLocalURL:)` on the bridge |
| `CapacitorBridge` initializer with `cordovaConfiguration` | The initializer without the `cordovaConfiguration` parameter |
| `CapacitorBridge.httpsInterceptorStartIdentifier` | `httpInterceptorStartIdentifier`. It handles all proxied requests. |
| `CapacitorUrlRequest.setRequestHeaders([String: String])` | `setRequestHeaders([String: Any])`. The replacement sets header values and does not append them. Repeated keys overwrite the previous value. |

### 10c: Cordova compatibility layer

Capacitor 9 adds the Cordova compatibility layer to an app only when the app has a Cordova plugin installed. If the plugin's native code uses classes of this layer (for example `com.getcapacitor.cordova.CordovaPlugin` on Android), the layer can be missing in an app. The plugin has no option to force the layer to be included. Only the app can do that, with `forceCordovaInclusion: true` in its Capacitor config file. Remove such references, or document that apps must set this option.

### 10d: iOS UIScene lifecycle

If the plugin observes app lifecycle or URL notifications on iOS, check it against the UIScene lifecycle of Capacitor 8.5. See the section "Audit iOS Code for the UIScene Lifecycle" in `SKILL.md` of this skill.

## Step 11: Sync and Test

```bash
npm install
```

If the migration tool did not run or stopped with an error, regenerate the Gradle wrapper JAR and the wrapper scripts for the version from Step 6b. The tool does this itself when it runs to the end.

Run it from the plugin root. The parentheses run the command in a subshell, so the shell stays in the plugin root:

```bash
(cd android && ./gradlew wrapper --gradle-version 9.8.2 --distribution-type all)
```

If `package.json` has a `verify` script, run it. In a plugin from the official generator it builds the plugin for iOS, Android and the web:

```bash
npm run verify
```

If the plugin has a test or example app (for example the folder `example-app/`), that app must be on Capacitor 9 too. Upgrade it with the `capacitor-app-upgrades` skill. Run that skill in the folder of the app and follow it from its Step 1, so that it also upgrades the other plugins of that app. Its sync and its builds count, so do not build a second time. Also build a release of the app with `minifyEnabled true` (see Step 8), if that skill did not build one.

In a Capacitor 9 app, `npx cap sync` points the `Package.swift` of each SPM plugin at the local `@capacitor/ios` package. If the example app installs the plugin from the plugin folder, this can change the `Package.swift` in the plugin root. The sync replaces the Capacitor dependency with a local path and sets `package:` of the `Capacitor` product to `capacitor-ios`. After the tests, and before a commit or a publish, read the file. If these two lines are no longer the lines from Step 9b, change both back.

## Error Handling

* If the automated upgrade tool (`@capacitor/plugin-migration-v8-to-v9`) fails, apply the manual steps above for the failing parts.
* If the tool reports that `npm install` failed, the plugin files are migrated but the dependencies are not installed. Fix the error that npm printed, or install the dependencies with the package manager of the project. The tool skips the Gradle wrapper in this case. Apply Step 6b and regenerate the wrapper (Step 11).
* If the tool reports that npm blocked the install scripts of packages (npm 12), review the listed packages. Approve each one with `npm install-scripts approve <package>`, then run `npm rebuild`. The tool does not need to run again.
* If the tool stops with `kotlin-kapt is not compatible with Gradle 9 built-in Kotlin`, `android/build.gradle` applies `kotlin-kapt`. Tell the user that the plugin must move from kapt to KSP first. This move is not part of this file.
* If the Android build fails at Gradle configuration time with an error about `proguard-android.txt` or `jcenter()`, apply Steps 7a and 7c.
* If the Android build fails with a duplicate plugin error for Kotlin, apply Step 7b.
* If the Android build of an app fails because two modules have the same namespace, see Step 7d.
* If Gradle prints `Implicit lookup of properties in parent projects has been deprecated`, apply Step 3 to every `hasProperty` call.
* If the iOS build or the package resolution fails because of the `Cordova` product, remove the `Cordova` product from `Package.swift` (Step 9b).
* If SPM cannot resolve the `capacitor` package, check that both the package URL and the `package:` name of the `Capacitor` product were changed in `Package.swift` (Step 9b).
* If iOS build fails, verify the deployment target is set to 16.0 in both the podspec and Package.swift (if applicable).
* If a feature of the plugin works in a debug build of an app and fails in a release build, R8 removed code that is still in use. Add a keep rule to `android/proguard-rules.pro` (Step 8).

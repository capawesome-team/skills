# Android Troubleshooting

Common Android issues and their solutions.

## Build Issues

### Gradle Sync Failed

**Symptom**: Android Studio shows "Gradle sync failed" or `npx cap sync android` fails.

**Solutions**:
1. Ensure the correct JDK is installed and configured:
   - Capacitor 6: JDK 17.
   - Capacitor 7: JDK 21.
   - Capacitor 8: JDK 21.
   - Capacitor 9: the JDK that Android Studio 2026.1.4 or newer ships. Without Android Studio, read the Java version from the line `sourceCompatibility JavaVersion.VERSION_<n>` in `android/app/capacitor.build.gradle` and use that JDK version. `npx cap sync android` writes this file.
   Check: `java -version`. Android Studio ships the matching JDK. In Android Studio: File > Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JDK.
2. Clean the project: `cd android && ./gradlew clean`.
3. Delete the Gradle caches: `rm -rf android/.gradle`. Delete `~/.gradle/caches` only after asking the user, because all projects on the machine share it.
4. Check that `android/variables.gradle` has the values of the Capacitor version (next section).

### `compileSdkVersion` or `targetSdkVersion` Errors

**Symptom**: Build fails with messages about SDK version incompatibility.

**Solution**: Set the values in `android/variables.gradle` to the minimums of the Capacitor version in `package.json`.

Capacitor 9:

```groovy
ext {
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
}
```

Capacitor 8:

```groovy
ext {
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
}
```

Capacitor 7:

```groovy
ext {
    minSdkVersion = 23
    compileSdkVersion = 35
    targetSdkVersion = 35
    androidxActivityVersion = '1.9.2'
    androidxAppCompatVersion = '1.7.0'
    androidxCoordinatorLayoutVersion = '1.2.0'
    androidxCoreVersion = '1.15.0'
    androidxFragmentVersion = '1.8.4'
    coreSplashScreenVersion = '1.0.1'
    androidxWebkitVersion = '1.12.1'
    junitVersion = '4.13.2'
    androidxJunitVersion = '1.2.1'
    androidxEspressoCoreVersion = '3.6.1'
    cordovaAndroidVersion = '10.1.1'
}
```

Keep other variables that plugins added to the file. If the project is on an older Capacitor version than the plugins need, upgrade Capacitor with the `capacitor-app-upgrades` skill.

### Gradle Version Incompatibility Error

**Symptom**: `Minimum supported Gradle version is X.X. Current version is Y.Y.`

This occurs when the Android Gradle Plugin (AGP) version is incompatible with the Gradle version of the wrapper.

**Solution**: Set both to the pair of the Capacitor version.

| Capacitor | AGP in `android/build.gradle` | Gradle in `android/gradle/wrapper/gradle-wrapper.properties` | `google-services` |
| --------- | ----------------------------- | ------------------------------------------------------------- | ----------------- |
| 6 | `8.2.1` | `8.2.1` | `4.4.0` |
| 7 | `8.7.2` | `8.11.1` | `4.4.2` |
| 8 | `8.13.0` | `8.14.3` | `4.4.4` |
| 9 | `9.4.1` | `9.8.2` | `4.5.0` |

For Capacitor 9, `android/build.gradle`:

```groovy
classpath 'com.android.tools.build:gradle:9.4.1'
classpath 'com.google.gms:google-services:4.5.0'
```

And `android/gradle/wrapper/gradle-wrapper.properties`:

```properties
distributionUrl=https\://services.gradle.org/distributions/gradle-9.8.2-all.zip
```

For an older Capacitor version, use the values of its row in the same two lines.

A change of this pair across a major version of Gradle is part of a Capacitor upgrade and needs more steps. Do not move a Capacitor 8 project to the pair of Capacitor 9 on its own. Use the `capacitor-app-upgrades` skill.

### Build Fails After an Upgrade to Capacitor 9

**Symptom**: The Gradle build fails in a project that was created before Capacitor 9 and now has `@capacitor/core` 9 in `package.json`.

Capacitor 9 moves to the Android Gradle Plugin 9 and Gradle 9. Both remove things that older project files still use. Find the row that fits the error:

| Error or sign | Cause | Fix |
| ------------- | ----- | --- |
| `Could not get unknown property 'cdvPluginPostBuildExtras' for project ':capacitor-cordova-android-plugins'` | The project files still name the Cordova module. Capacitor 9 adds this module only when a Cordova plugin is installed. | See the diffs below. |
| The build fails at configuration time in a `build.gradle` that calls `jcenter()` | Gradle 9 removed `jcenter()`. | Replace `jcenter()` with `mavenCentral()` in every `build.gradle` under `android/`. If the call is in a plugin under `node_modules/`, update the plugin. |
| A duplicate plugin failure for Kotlin | The Android Gradle Plugin 9 brings Kotlin itself. | In the `build.gradle` files under `android/`, remove the line `apply plugin: 'kotlin-android'` and the dependencies `org.jetbrains.kotlin:kotlin-gradle-plugin` and `org.jetbrains.kotlin:kotlin-stdlib`. |
| A duplicate class error, and a `build.gradle` of the app or of a plugin depends on `androidx.core:core-ktx` in a version below `1.19.0` | Version 1.19.0 of `androidx.core:core` took over the content of `core-ktx`. | Remove the `core-ktx` dependency, or replace it with `androidx.core:core` in the version of `androidxCoreVersion`. |
| `android/app/build.gradle` still has `getDefaultProguardFile('proguard-android.txt')` | The Android Gradle Plugin 9 removed the file `proguard-android.txt`. | Replace it with `getDefaultProguardFile('proguard-android-optimize.txt')`. |
| `android/gradle.properties` has one of the ten `android.*` flags listed under "For the last row" below | The AGP Upgrade Assistant of Android Studio writes these flags to keep the behavior of the Android Gradle Plugin 8. A Capacitor 9 app needs none of them. Two of them break the build. `android.builtInKotlin=false` turns off the Kotlin support of the Android Gradle Plugin 9. `android.sdk.defaultTargetSdkToCompileSdkIfUnset=false` stops it from taking `targetSdkVersion` from `compileSdkVersion`. | Remove every one of these lines. |

For the first row, remove these lines. `npx cap sync android` adds the module back in the generated files when a Cordova plugin needs it.

`android/settings.gradle`:

```diff
 include ':app'
-include ':capacitor-cordova-android-plugins'
-project(':capacitor-cordova-android-plugins').projectDir = new File('./capacitor-cordova-android-plugins/')

 apply from: 'capacitor.settings.gradle'
```

`android/app/build.gradle`:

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

If the app loads `.aar` files from `android/app/libs` by name, keep a `repositories { flatDir { dirs 'libs' } }` block.

If native code of the app uses classes of the Cordova layer, such as `com.getcapacitor.cordova.CordovaPlugin`, and no Cordova plugin is installed, these classes are no longer found. Remove the use, or set `forceCordovaInclusion` to `true` in the Capacitor configuration file and run `npx cap sync android`.

For the last row, remove every one of these lines that `android/gradle.properties` has:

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

These are single fixes. The full list of steps for Capacitor 9 is in the `capacitor-app-upgrades` skill and in the official guide: https://capacitorjs.com/docs/v9/updating/9-0

### Gradle Property Syntax Warnings (Capacitor 8+)

**Symptom**: Gradle warns that the property assignment syntax without `=` is deprecated.

**Solution**: Gradle now recommends an `=` before the value. In `android/app/build.gradle`:

```diff
 android {
-    namespace "com.example.app"
-    compileSdk rootProject.ext.compileSdkVersion
+    namespace = "com.example.app"
+    compileSdk = rootProject.ext.compileSdkVersion
     defaultConfig {
         aaptOptions {
-            ignoreAssetsPattern '!.svn:!.git:!.ds_store:!*.scc:.*:!CVS:!thumbs.db:!picasa.ini:!*~'
+            ignoreAssetsPattern = '!.svn:!.git:!.ds_store:!*.scc:.*:!CVS:!thumbs.db:!picasa.ini:!*~'
         }
     }
 }
```

Apply the same change to every other property assignment without `=` in the `.gradle` files of `android/`.

### WebView Reloads When the App Is Resized (Capacitor 8 and 9)

**Symptom**: The app restarts its web content when the window size or the display density changes.

**Solution**: Add `density` to `android:configChanges` of the main activity in `android/app/src/main/AndroidManifest.xml`:

```diff
- android:configChanges="orientation|keyboardHidden|keyboard|screenSize|locale|smallestScreenSize|screenLayout|uiMode|navigation"
+ android:configChanges="orientation|keyboardHidden|keyboard|screenSize|locale|smallestScreenSize|screenLayout|uiMode|navigation|density"
```

### `JAVA_HOME` Not Set

**Symptom**: Build fails with `JAVA_HOME is not set` or `could not find tools.jar`.

**Solution**: Set `JAVA_HOME` to the JDK installation path:

```bash
# macOS (Zulu JDK 21 example)
export JAVA_HOME=/Library/Java/JavaVirtualMachines/zulu-21.jdk/Contents/Home

# Or use Android Studio's bundled JDK
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
```

Add to `~/.zshrc` or `~/.bashrc` for persistence.

## Runtime Issues

### Blank Screen

A blank screen can have many causes.

#### With Live Reload

1. The development server must bind to all network interfaces, not just `localhost`. Use the `--external` flag:
   ```bash
   ionic cap run android -l --external
   ```
2. Verify the device can access the development server by opening the URL in the device's browser. The device must be on the same network and not blocked by a firewall.
3. Check that Content Security Policy (CSP) or other security mechanisms are not blocking content — open Chrome DevTools via `chrome://inspect` and check the Console.
4. If the WebView shows `net::ERR_LOCAL_NETWORK_PERMISSION_MISSING`, the app is a Capacitor 9 app on Android 17 without the local network permission. See the section "Android 17" in `references/live-reload.md`.
5. If `npx cap run android` rejects `--live-reload`, `--host` or `--port`, the project is on Capacitor 9. Use `npx cap run android --url <dev-server-url>` (see `references/live-reload.md`).

#### Without Live Reload

1. **Web assets not copied**: Run `npx cap sync android`.
2. **Wrong `webDir`**: Verify `webDir` in `capacitor.config.ts` matches the web build output directory.
3. **Outdated WebView**: Capacitor 8 requires Android 7 (API 24) or later. Capacitor 9 requires Android 8 (API 26) or later. Both require Android System WebView version 60+ (the default of `android.minWebViewVersion`). Check via device Settings > Developer options > WebView implementation.
4. **Angular browserslist**: If using Angular, ensure `.browserslistrc` or `browserslist` includes the required browser versions. The Angular CLI uses this for code optimization.
5. **JavaScript error**: Connect Chrome DevTools via `chrome://inspect` and check the Console for errors.

### Plugin Not Found at Runtime

**Symptom**: `"PluginName" plugin is not implemented` or `Capacitor plugin "PluginName" not found` in logcat.

**Solutions**:
1. Verify the plugin is installed and listed in `package.json`.
2. Run `npx cap sync android`. Then run `npx cap ls android` and verify the plugin is listed.
3. Ask the user to sync Gradle in Android Studio: **File > Sync Project with Gradle Files**.
4. Make sure no conflicting plugin is installed (e.g., two different push notification plugins).
5. Check that the plugin's Android implementation exists in `node_modules/<plugin>/android/`.
6. Make sure the Node.js version fits the Capacitor version: 18+ for Capacitor 6, 20+ for Capacitor 7, 22+ for Capacitor 8, 24+ for Capacitor 9. Run `node -v` to check.
7. Run `npx cap doctor` to verify the Capacitor versions. With npm 12 and Capacitor CLI 8.6.0 or later, it also lists packages whose install scripts npm blocked. Approve them with `npm install-scripts approve <package>` and run `npm rebuild`.
8. In a release build with `minifyEnabled true`, see "ProGuard / R8 Stripping Plugin Code" below.

### Content Is Hidden Behind the Status Bar or the Navigation Bar

**Symptom**: Since targeting SDK 35 or later, a header sits under the status bar or a button sits under the navigation bar.

**Solution**: Android enforces edge-to-edge for apps that target SDK 35 or later. See `references/edge-to-edge.md` and `references/safe-area.md`.

### `net::ERR_CLEARTEXT_NOT_PERMITTED`

**Symptom**: Network requests to HTTP URLs fail.

**Solution**: Android 9+ blocks cleartext (HTTP) traffic by default. Options:
1. Use HTTPS for all API endpoints (recommended).
2. If HTTP is required for development, set `server.cleartext: true` in `capacitor.config.ts`.
3. For specific domains, add a network security config in `android/app/src/main/res/xml/network_security_config.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">10.0.2.2</domain>
    </domain-config>
</network-security-config>
```

And reference it in `AndroidManifest.xml`:

```diff
 <application
+    android:networkSecurityConfig="@xml/network_security_config"
     ...>
```

### Requests to Devices on the Local Network Fail on Android 17 (Capacitor 9)

**Symptom**: In a Capacitor 9 app on Android 17, requests to an address on the local network time out or fail without a clear error. Examples are a local server, a printer or a smart-home device. Requests to the internet work. Devices with Android 16 or lower are not affected.

**Cause**: A Capacitor 9 app targets API 37. Such an app needs the runtime permission `ACCESS_LOCAL_NETWORK` to connect to devices on the local network. This covers `CapacitorHttp`, `fetch`, `XMLHttpRequest`, WebSocket and TCP connections. UDP sockets fail with `EPERM`.

**Solution**:
1. Declare the permission in `android/app/src/main/AndroidManifest.xml`, inside the `<manifest>` tag. Older Android versions ignore the entry:

   ```diff
        <uses-permission android:name="android.permission.INTERNET" />
   +    <uses-permission android:name="android.permission.ACCESS_LOCAL_NETWORK" />
    </manifest>
   ```

2. Request the permission at runtime, before the first request to a local address. Capacitor has no plugin for this. Use a plugin that requests it, or write a local plugin that declares the permission and uses the permission request flow of Capacitor (see the `capacitor-plugin-development` skill). Android shows the dialog for "Nearby devices".
3. If the user denied the request twice, Android no longer shows the dialog. Guide the user to Settings > Apps > [App] > Permissions > Nearby devices.
4. Plain HTTP requests to a local address also need cleartext traffic (see `net::ERR_CLEARTEXT_NOT_PERMITTED` above).

If the WebView itself loads the app from a local address, as with live reload, see the section "Android 17" in `references/live-reload.md`.

Guide: https://capacitorjs.com/docs/v9/android/configuration#accessing-devices-on-the-local-network

### Camera/Permission Issues

**Symptom**: Camera, geolocation, or other permission-protected features do not work.

**Solutions**:
1. Verify permissions are declared in `android/app/src/main/AndroidManifest.xml`.
2. Request the permission at runtime. Call the plugin's `requestPermissions()` method before using the feature. On Android 13+ (API 33) this also applies to notifications.
3. Check if the user denied the permission permanently. If so, guide them to Settings > Apps > [App] > Permissions.

### ProGuard / R8 Stripping Plugin Code

**Symptom**: Plugin works in debug but crashes in release builds with `minifyEnabled true`. A `NullPointerException` at `com.getcapacitor.Plugin.getPermissionStates` during startup means R8 full mode removed the Capacitor annotations, which happens on Capacitor below 8.6.0.

**Solution**: Upgrade to Capacitor 8.6.0, which ships the annotation keep rule, or add it to `android/app/proguard-rules.pro`. In both cases, also add the rules a plugin documents in its README:

```
-keep @interface com.getcapacitor.** { *; }
-keep class your.plugin.package.** { *; }
```

Do not add `-keep class com.getcapacitor.** { *; }`. `@capacitor/android` already ships consumer rules for plugin classes, and the broad rule blocks the optimization that Google Play measures. For the full R8 setup, including the Google Play DEX code optimization requirement, use the `capacitor-android-dex-optimization` skill.

**Capacitor 9**: R8 is on by default in release builds. A new Capacitor 9 project has `minifyEnabled true` in the `release` block of `android/app/build.gradle`, and the upgrade to Capacitor 9 turns it on. So a problem that shows only in the release build can appear for the first time right after the upgrade. R8 does not run in debug builds. Always test a release build.

- Capacitor 9 and the official plugins ship the rules they need, so the annotation rule above is not needed there.
- If a class of the app or of a plugin is missing at runtime, add a narrow keep rule for the class in the error to `android/app/proguard-rules.pro`, for example `-keep class com.example.MyModel { <fields>; }`. Do not keep a whole package.
- If the release build fails with "Missing classes", add the rules that R8 lists in `android/app/build/outputs/mapping/release/missing_rules.txt`.
- To turn R8 off, set `minifyEnabled false` in the `release` block.

**Libraries with old keep rules (Capacitor 9)**: The Android Gradle Plugin 9 no longer keeps a constructor just because its class is kept. Older versions of the libraries below rely on that, so they fail at runtime in a release build. The fix is the rule of the library, not a `{ <fields>; }` rule. If a dependency of the app brings one of them in a version below "Fixed in", upgrade the library or add its rule to `android/app/proguard-rules.pro`:

| Library | Fixed in | Rule |
| ------- | -------- | ---- |
| Room | 2.7 | `-keep class * extends androidx.room.RoomDatabase { <init>(); }` |
| WorkManager | 2.10 | `-keepclassmembers class * extends androidx.work.InputMerger { <init>(); }` |
| firebase-components, used by Firebase and ML Kit | 18.0.1 | `-keep class * implements com.google.firebase.components.ComponentRegistrar { <init>(); }` |

If another library fails the same way, copy its class-only keep rule into `android/app/proguard-rules.pro` and add `{ <init>(); }` to it.

Guide: https://capacitorjs.com/docs/v9/android/troubleshooting#using-r8

## Debugging

### View Logs

```bash
adb logcat | grep -i capacitor
```

Or filter by tag in Android Studio's Logcat panel: `Capacitor`, `Capacitor/Plugin`, or the specific plugin tag.

### Remote WebView Debugging

1. Set `android.webContentsDebuggingEnabled: true` in `capacitor.config.ts`.
2. Run the app on a device or emulator.
3. Open `chrome://inspect` in Chrome.
4. Click **inspect** on the listed WebView.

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
   Check: `java -version`. Android Studio ships the matching JDK. In Android Studio: File > Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JDK.
2. Clean the project: `cd android && ./gradlew clean`.
3. Delete the Gradle caches: `rm -rf android/.gradle`. Delete `~/.gradle/caches` only after asking the user, because all projects on the machine share it.
4. Check that `android/variables.gradle` has the values of the Capacitor version (next section).

### `compileSdkVersion` or `targetSdkVersion` Errors

**Symptom**: Build fails with messages about SDK version incompatibility.

**Solution**: Set the values in `android/variables.gradle` to the minimums of the Capacitor version in `package.json`.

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

For Capacitor 8, `android/build.gradle`:

```groovy
classpath 'com.android.tools.build:gradle:8.13.0'
classpath 'com.google.gms:google-services:4.4.4'
```

And `android/gradle/wrapper/gradle-wrapper.properties`:

```properties
distributionUrl=https\://services.gradle.org/distributions/gradle-8.14.3-all.zip
```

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

### WebView Reloads When the App Is Resized (Capacitor 8)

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

#### Without Live Reload

1. **Web assets not copied**: Run `npx cap sync android`.
2. **Wrong `webDir`**: Verify `webDir` in `capacitor.config.ts` matches the web build output directory.
3. **Outdated WebView**: Capacitor requires Android 7 or later and Android System WebView version 60+ (the default of `android.minWebViewVersion`). Check via device Settings > Developer options > WebView implementation.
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
6. Make sure the Node.js version fits the Capacitor version: 18+ for Capacitor 6, 20+ for Capacitor 7, 22+ for Capacitor 8. Run `node -v` to check.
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

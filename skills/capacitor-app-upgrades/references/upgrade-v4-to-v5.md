# Upgrade: Capacitor 4 → 5

> **Note:** Do not run `npx cap migrate`. Apply all steps below by hand, so that every change is visible and uses the version of this step.

## Step 1: Update Capacitor Dependencies

```bash
npm i @capacitor/core@latest-5
npm i -D @capacitor/cli@latest-5
npm i @capacitor/android@latest-5 @capacitor/ios@latest-5
```

## Step 2: Update Android Project Variables

In `android/variables.gradle`:

```groovy
minSdkVersion = 22
compileSdkVersion = 33
targetSdkVersion = 33
androidxActivityVersion = '1.7.0'
androidxAppCompatVersion = '1.6.1'
androidxCoordinatorLayoutVersion = '1.2.0'
androidxCoreVersion = '1.10.0'
androidxFragmentVersion = '1.5.6'
coreSplashScreenVersion = '1.0.0'
androidxWebkitVersion = '1.6.1'
junitVersion = '4.13.2'
androidxJunitVersion = '1.1.5'
androidxEspressoCoreVersion = '3.5.1'
cordovaAndroidVersion = '10.1.1'
```

## Step 3: Update Android Gradle Configuration

### 3a: Update Gradle plugin to 8.0.0

In `android/build.gradle`:

```diff
 dependencies {
-    classpath 'com.android.tools.build:gradle:7.2.1'
+    classpath 'com.android.tools.build:gradle:8.0.0'
 }
```

### 3b: Update Google Services plugin (if used)

```diff
-classpath 'com.google.gms:google-services:4.3.13'
+classpath 'com.google.gms:google-services:4.3.15'
```

### 3c: Update Gradle wrapper to 8.0.2

In `android/gradle/wrapper/gradle-wrapper.properties`:

```diff
-distributionUrl=https\://services.gradle.org/distributions/gradle-7.4.2-all.zip
+distributionUrl=https\://services.gradle.org/distributions/gradle-8.0.2-all.zip
```

### 3d: Disable Jetifier

In `android/gradle.properties`, remove the Jetifier line if no plugins still use old Android support libraries:

```diff
 android.useAndroidX=true
-# Automatically convert third-party libraries to use AndroidX
-android.enableJetifier=true
```

### 3e: Move package to build.gradle

Remove `package` from `android/app/src/main/AndroidManifest.xml` and add `namespace` to `android/app/build.gradle`:

```diff
# AndroidManifest.xml
-<manifest xmlns:android="http://schemas.android.com/apk/res/android"
-    package="[YOUR_PACKAGE_ID]">
+<manifest xmlns:android="http://schemas.android.com/apk/res/android">
```

```diff
# app/build.gradle
 android {
+    namespace "[YOUR_PACKAGE_ID]"
     compileSdkVersion rootProject.ext.compileSdkVersion
```

### 3f: Update Kotlin version (if used)

Update `kotlin_version` to `'1.8.20'`.

## Step 4: Set androidScheme

To prepare for Capacitor 6 where `https` becomes the default, explicitly set the scheme to `http` in the Capacitor config to avoid data loss:

```typescript
{
  server: {
    androidScheme: "http"
  }
}
```

## Step 5: Update iOS Configuration

### 5a: Update .gitignore

In `ios/.gitignore`:

```diff
-App/Podfile.lock
+App/output
```

### 5b: Update App Icon

Xcode 14 supports a single 1024x1024 app icon. Remove unnecessary sizes from `ios/App/App/Assets.xcassets/AppIcon.appiconset`. This step is optional.

## Step 6: Update Official Plugins

Update all `@capacitor/*` plugins to v5. Install each plugin that is listed in `package.json` with the major version `5`, for example:

```bash
npm i @capacitor/app@5 @capacitor/haptics@5 @capacitor/keyboard@5 @capacitor/status-bar@5
```

### Official Plugin Breaking Changes

#### Action Sheet

- `androidxMaterialVersion` updated to `1.8.0`.

#### Browser

- `androidxBrowserVersion` updated to `1.5.0`.

#### Camera

- Android 13 requires `<uses-permission android:name="android.permission.READ_MEDIA_IMAGES"/>` in `AndroidManifest.xml`.
- `androidxMaterialVersion` updated to `1.8.0`.
- `androidxExifInterfaceVersion` updated to `1.3.6`.

#### Device

- `DeviceId.uuid` renamed to `DeviceId.identifier`.
- On iOS 16+, `DeviceInfo.name` returns a generic name unless the appropriate [entitlements](https://developer.apple.com/documentation/bundleresources/entitlements/com_apple_developer_device-information_user-assigned-device-name) are added.

#### Geolocation

- `playServicesLocationVersion` updated to `21.0.1`.

#### Google Maps

- `googleMapsPlayServicesVersion` updated to `18.1.0`.
- `googleMapsUtilsVersion` updated to `3.4.0`.
- `googleMapsKtxVersion` updated to `3.4.0`.
- `googleMapsUtilsKtxVersion` updated to `3.4.0`.
- `kotlinxCoroutinesVersion` updated to `1.6.4`.
- `androidxCoreKTXVersion` updated to `1.10.0`.
- `kotlin_version` updated to `1.8.20`.

#### Local Notifications

- Android 13 requires runtime permission check via `checkPermissions()` and `requestPermissions()` when targeting SDK 33.

#### Push Notifications

- Android 13 requires runtime permission check via `checkPermissions()` and `requestPermissions()` when targeting SDK 33.
- `firebaseMessagingVersion` updated to `23.1.2`.

#### Status Bar

- On iOS, the default status bar animation changed to `FADE`.

## Step 7: Sync and Test

```bash
npx cap sync
npx cap run android --target <android-target-id>
npx cap run ios --target <ios-target-id>
```

Get the target IDs with `npx cap run android --list` and `npx cap run ios --list`. Without `--target` the CLI asks for a device in the terminal when more than one is available.

## Error Handling

* If Android build fails, run **Tools > AGP Upgrade Assistant** in Android Studio.
* If Jetifier removal causes build errors, a dependency still uses old support libraries — re-enable Jetifier or update the dependency.

# Photo Viewer

Capacitor community plugin for displaying photos in a fullscreen viewer with zoom and sharing features.

**Package:** `@capacitor-community/photoviewer`

**Platforms:** Android, iOS, Web
**Documentation:** https://github.com/capacitor-community/photoviewer

## Installation

```bash
npm install @capacitor-community/photoviewer@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`.

## Configuration

### Plugin Configuration

In `capacitor.config.ts` (or `capacitor.config.json`), configure the image download location:

```ts
const config: CapacitorConfig = {
  plugins: {
    PhotoViewer: {
      iosImageLocation: 'Library/Images',
      androidImageLocation: 'Files/Images',
    },
  },
};
```

### iOS

Add to `ios/App/App/Info.plist`:

```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>We need to write photos.</string>
```

### Android

1. In `android/app/src/main/res/xml/file_paths.xml`, add:

```xml
<files-path name="files" path="."/>
```

2. In `android/app/build.gradle` (module-level), add the JitPack repository before the `dependencies` block. If the file already has a `repositories` block, add only the `maven` line to it:

```diff
+repositories {
+    maven { url = 'https://jitpack.io' }
+}
+
 dependencies {
```

3. The app needs no Kotlin setup and no data binding for this plugin. A Capacitor 9 app does not build with the `kotlin-android` plugin. Check that the app has none of these lines:

```bash
grep -n "kotlin-android\|kotlin-kapt\|dataBinding\|core-ktx\|kotlin-stdlib-jdk7" android/app/build.gradle
grep -n "kotlin_version\|kotlin-gradle-plugin" android/build.gradle
```

If a command prints a line, remove these lines. The version numbers in the project can differ. If the app's own code or another plugin uses one of the lines, tell the user before removing it.

In `android/app/build.gradle`:

```diff
 apply plugin: 'com.android.application'
-apply plugin: 'kotlin-android'
-apply plugin: 'kotlin-kapt'
```

```diff
-    buildFeatures {
-        dataBinding = true
-    }
```

```diff
-    implementation "androidx.core:core-ktx:1.15.0"
-    implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk7:$kotlin_version"
```

In `android/build.gradle` (project-level):

```diff
 buildscript {
-    ext.kotlin_version = '1.9.25'
     dependencies {
-        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"
     }
 }
```

### Web

Install the companion Stencil component:

```bash
npm install --save-dev jeep-photoviewer@latest
```

## Usage

```typescript
import { PhotoViewer } from '@capacitor-community/photoviewer';

// Show multiple images in a gallery/slider
await PhotoViewer.show({
  images: [
    { url: 'https://example.com/photo1.jpg', title: 'Photo 1' },
    { url: 'https://example.com/photo2.jpg', title: 'Photo 2' },
  ],
  mode: 'slider',
});

// Show with custom HTTP headers
await PhotoViewer.show({
  images: [
    { url: 'https://example.com/photo1.jpg', title: 'Photo 1' },
  ],
  options: {
    customHeaders: {
      accept: 'image/jpeg, image/png',
      cookie: 'session=foo;',
    },
  },
});
```

## Notes

- Supports images from web URLs, base64 data, and local device file paths.
- Gallery mode (multiple images): tap to go fullscreen, double-tap or pinch to zoom.
- Single image mode: pinch-zoom, pan, double-tap to max zoom.
- `saveImageFromHttpToInternal` and `getInternalImagePaths` are iOS-only methods.
- On iOS, creating a movie from photos in the All Photos folder is supported.

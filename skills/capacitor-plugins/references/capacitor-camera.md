# Camera

Photo capture, video recording, gallery selection and photo editing.

**Package:** `@capacitor/camera`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/camera

## Installation

```bash
npm install @capacitor/camera@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

## Configuration

### iOS

Add to `ios/App/App/Info.plist`:

```xml
<key>NSCameraUsageDescription</key>
<string>Camera access is required to take photos.</string>
<key>NSPhotoLibraryAddUsageDescription</key>
<string>Photo library access is required to save photos.</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>Photo library access is required to select photos.</string>
```

### Android

The plugin needs no permissions, unless `saveToGallery: true` is used. Only then add to `android/app/src/main/AndroidManifest.xml` before `<application>`:

```xml
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" android:maxSdkVersion="32"/>
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="29"/>
```

Gallery selection uses the Android Photo Picker (Android 11, API level 30, or higher). Optional. To let Google Play services install a backported photo picker on older devices, add this inside the `<application>` tag of `android/app/src/main/AndroidManifest.xml`. Without it, such devices fall back to `Intent.ACTION_OPEN_DOCUMENT`.

```xml
<service android:name="com.google.android.gms.metadata.ModuleDependencies"
    android:enabled="false"
    android:exported="false"
    tools:ignore="MissingClass">
    <intent-filter>
        <action android:name="com.google.android.gms.metadata.MODULE_DEPENDENCIES" />
    </intent-filter>
    <meta-data android:name="photopicker_activity:0:required" android:value="" />
</service>
```

The `tools:ignore` attribute needs `xmlns:tools="http://schemas.android.com/tools"` on the `<manifest>` tag.

Optional `android/variables.gradle` variables:
- `androidxExifInterfaceVersion`: In version 9 the default is `1.4.2`. In version 8 it is `1.4.1`.
- `androidxMaterialVersion`: In version 9 the default is `1.14.0`. In version 8 it is `1.13.0`.

### Web

Optional. With PWA Elements, `takePhoto()` shows a camera UI. Without them it falls back to an `<input type="file">` picker. `chooseFromGallery()` always uses `<input type="file">` on Web.

```bash
npm install @ionic/pwa-elements
```

Register the elements in the entry file of the app (for example `src/main.ts` or `src/main.tsx`), before the app is rendered:

```typescript
import { defineCustomElements } from '@ionic/pwa-elements/loader';

defineCustomElements(window);
```

## Usage

Requires `@capacitor/camera` 8.1.0 or newer. Check the installed version in `package.json`. For older versions see the notes.

```typescript
import { Camera, MediaTypeSelection } from '@capacitor/camera';

const photo = await Camera.takePhoto({
  quality: 90,
  includeMetadata: true,
});
const imageUrl = photo.webPath;

const { results } = await Camera.chooseFromGallery({
  mediaType: MediaTypeSelection.All,
  allowMultipleSelection: true,
  limit: 5,
});
for (const item of results) {
  console.log(item.type, item.webPath);
}

const video = await Camera.recordVideo({ saveToGallery: false });
await Camera.playVideo({ uri: video.uri });
```

## Notes

- Version 8.1.0 deprecates `getPhoto()` and `pickImages()`. Use `takePhoto()` for the camera and `chooseFromGallery()` for the gallery. With a version before 8.1.0, use `Camera.getPhoto({ resultType: CameraResultType.Uri, source: CameraSource.Camera })`.
- The new API has no source prompt. Build the choice between camera and gallery in the app, for example with `@capacitor/action-sheet`.
- The new API has no `resultType`. A `MediaResult` has `uri` (not on Web), `webPath`, `thumbnail` (base64), `saved` and `metadata` (only with `includeMetadata: true`).
- Option renames: `width` and `height` are now `targetWidth` and `targetHeight` and must be used together. `direction` is now `cameraDirection`. `allowEditing: true` is now `editable: 'in-app'`.
- `editPhoto({ inputImage })` edits a base64 image. `editURIPhoto({ uri })` edits a file.
- On Android, the camera runs in a separate activity. Listen for `appRestoredResult` of `@capacitor/app` to get the result if the system closed the app in the meantime.
- Errors from the native layer have a structured `code`, for example `OS-PLUG-CAMR-0003`.
- `pickLimitedLibraryPhotos()` and `getLimitedLibraryPhotos()` are for the limited photo library access on iOS.

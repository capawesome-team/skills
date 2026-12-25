# File Picker

Capacitor plugin to select files, directories, images, or videos from the device.

**Package:** `@capawesome/capacitor-file-picker`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/file-picker.md

## Installation

```bash
npm install @capawesome/capacitor-file-picker@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

### Android

#### Variables

This plugin uses the following project variable (defined in `android/variables.gradle`):

- `$androidxActivityVersion` version of `androidx.activity:activity` (default: `1.13.0`)

#### Permissions

Add permissions to `android/app/src/main/AndroidManifest.xml` before or after the `application` tag:

```xml
<!-- Needed if you want to retrieve unredacted EXIF metadata from photos -->
<uses-permission android:name="android.permission.ACCESS_MEDIA_LOCATION" />
<!-- Needed if you want to read files from external storage -->
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
```

### iOS (Mac Catalyst only)

To use the plugin with Mac Catalyst, the app needs this entitlement. It lets the app read files that the user selects. Add the key by the rule in [ios-entitlements.md](ios-entitlements.md). If the rule sends the user to Xcode, the capability to add is **App Sandbox**, with read access to files that the user selects:

```xml
<key>com.apple.security.files.user-selected.read-only</key>
<true/>
```

## Usage

### Pick Files

```typescript
import { FilePicker } from '@capawesome/capacitor-file-picker';

const pickFiles = async () => {
  const result = await FilePicker.pickFiles({
    types: ['image/png'],
    limit: 1,
  });
  const file = result.files[0];
  console.log(file.name, file.mimeType, file.size);
};
```

### Pick Images / Videos / Media

```typescript
const pickImages = async () => {
  const result = await FilePicker.pickImages();
};

const pickVideos = async () => {
  const result = await FilePicker.pickVideos();
};

const pickMedia = async () => {
  const result = await FilePicker.pickMedia();
};
```

### Pick Directory

```typescript
const pickDirectory = async () => {
  const result = await FilePicker.pickDirectory();
  console.log(result.path);
};
```

## Key Options

- `pickFiles` options: `types` (MIME type array), `limit` (0=unlimited, 1=single), `readData` (boolean, default false).
- `pickImages`/`pickVideos`/`pickMedia` options: `limit`, `readData`, `skipTranscoding` (iOS, default true), `ordered` (iOS only).
- `copyFile`: Copy a file from one path to another with optional `overwrite` flag.
- `convertHeicToJpeg`: Convert HEIC to JPEG (iOS only).
- `convertRawToJpeg`: Convert a RAW image to JPEG (iOS only).

## Notes

- `pickDirectory()` is only available on Android and iOS. On iOS the result also holds a `bookmark` (base64-encoded security-scoped bookmark) to retain access to the directory across app launches.
- The `pickerDismissed` event is only available on iOS.
- `pickImages()`/`pickVideos()`/`pickMedia()` are only available on Android and iOS.
- Reading large files with `readData: true` can cause app crashes; prefer the fetch API with blob instead.
- Permissions (`checkPermissions`/`requestPermissions`) are Android only. On iOS, both methods reject with the error code `UNIMPLEMENTED`.

# Photo Editor

Capacitor plugin that allows the user to edit a photo using an installed photo editing app.

**Package:** `@capawesome/capacitor-photo-editor`
**Platforms:** Android
**Documentation:** https://capawesome.io/docs/sdks/capacitor/photo-editor.md

## Installation

```bash
npm install @capawesome/capacitor-photo-editor@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Android

The directories that hold the photos to edit must be listed in `android/app/src/main/res/xml/file_paths.xml`. If the file does not exist, create it with this content. If it exists, add the missing entries:

```xml
<?xml version="1.0" encoding="utf-8"?>
<paths xmlns:android="http://schemas.android.com/apk/res/android">
    <files-path name="files" path="." />
    <cache-path name="cache" path="." />
    <external-files-path name="external-files" path="." />
    <external-cache-path name="external-cache" path="." />
    <external-path name="external" path="." />
</paths>
```

## Usage

### Edit a photo

```typescript
import { PhotoEditor } from '@capawesome/capacitor-photo-editor';

await PhotoEditor.editPhoto({ path: 'data/image.png' });
```

## Notes

- Only available on Android.
- A suitable photo editing app must be installed on the device (e.g. Google Photos).
- The user should overwrite the image when saving so that the path to the image is not lost.
- No configuration is required beyond the `file_paths.xml` setup.

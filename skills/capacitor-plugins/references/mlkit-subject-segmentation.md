# MLKit Subject Segmentation

Unofficial Capacitor plugin for ML Kit Subject Segmentation. Segments any foreground subject (not just people).

**Package:** `@capacitor-mlkit/subject-segmentation`

**Platforms:** Android
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/subject-segmentation.md

## Installation

```bash
npm install @capacitor-mlkit/subject-segmentation@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7, use `@7`. This plugin has no version for Capacitor 6 or older.

## Configuration

### Android

Add inside `<application>` in `android/app/src/main/AndroidManifest.xml`:

```xml
<meta-data android:name="com.google.mlkit.vision.DEPENDENCIES" android:value="subject_segment"/>
```

If the entry already exists for another ML Kit model, add `subject_segment` to its comma-separated value, for example `android:value="face,subject_segment"`.

### iOS

Not supported. The plugin ships no iOS code. On iOS every method rejects with the error code `UNIMPLEMENTED`, also `addListener()` and `removeAllListeners()`. Call the plugin only on Android. On the Web the methods reject as unimplemented.

## Usage

```typescript
import { SubjectSegmentation } from '@capacitor-mlkit/subject-segmentation';

const { path } = await SubjectSegmentation.processImage({
  path: 'path/to/image.jpg',
  confidence: 0.7,
});
```

## Notes

- Options: `width`, `height`, `confidence` (default: 0.9).
- The plugin works on an image file. It needs no camera permission.
- The result has the `path` of the segmented image file and its `width` and `height`.
- Check module availability with `isGoogleSubjectSegmentationModuleAvailable()` and install with `installGoogleSubjectSegmentationModule()`.
- Module installation is async — use `addListener('googleSubjectSegmentationModuleInstallProgress')` to track.

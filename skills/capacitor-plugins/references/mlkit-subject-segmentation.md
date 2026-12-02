# MLKit Subject Segmentation

Unofficial Capacitor plugin for ML Kit Subject Segmentation. Segments any foreground subject (not just people).

**Package:** `@capacitor-mlkit/subject-segmentation`

**Platforms:** Android (API 24+)
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/subject-segmentation/

## Installation

```bash
npm install @capacitor-mlkit/subject-segmentation
npx cap sync
```

## Configuration

### Android

Minimum API level: 24.

Add inside `<application>` in `android/app/src/main/AndroidManifest.xml`:

```xml
<meta-data android:name="com.google.mlkit.vision.DEPENDENCIES" android:value="subject_segment"/>
```

If the entry already exists for another ML Kit model, add `subject_segment` to its comma-separated value, for example `android:value="face,subject_segment"`.

### iOS

Not supported. All methods reject as unimplemented on iOS and on the Web.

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

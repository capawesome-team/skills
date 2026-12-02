# MLKit Face Detection

Unofficial Capacitor plugin for ML Kit Face Detection. Detects faces in images with landmarks, contours, and classification.

**Package:** `@capacitor-mlkit/face-detection`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/face-detection/

## Installation

On iOS the plugin supports only CocoaPods, because the ML Kit SDK does not support Swift Package Manager (SPM). Check before the install:

- If `ios/App/Podfile` exists, the project uses CocoaPods. Go on.
- If `ios/App/CapApp-SPM/Package.swift` exists, the project uses SPM and this plugin cannot be added on iOS. Tell the user and do not install the plugin before the user decides how to go on.

```bash
npm install @capacitor-mlkit/face-detection
npx cap sync
```

## Configuration

### Android

Add inside `<application>` in `android/app/src/main/AndroidManifest.xml`:

```xml
<meta-data android:name="com.google.mlkit.vision.DEPENDENCIES" android:value="face"/>
```

If the entry already exists for another ML Kit model, add `face` to its comma-separated value, for example `android:value="face,barcode_ui"`.

Optional `android/variables.gradle` variables:
- `mlkitFaceDetectionVersion` (default: `16.1.7`)
- `playServicesMlkitFaceDetectionVersion` (default: `17.1.0`)

### iOS

Set the deployment target in `ios/App/Podfile` to at least `15.5`:

```ruby
platform :ios, '15.5'
```

## Usage

```typescript
import { FaceDetection, PerformanceMode, LandmarkMode, ContourMode, ClassificationMode } from '@capacitor-mlkit/face-detection';

const { faces } = await FaceDetection.processImage({
  path: 'path/to/image.jpg',
  performanceMode: PerformanceMode.Fast,
  landmarkMode: LandmarkMode.All,
  contourMode: ContourMode.All,
  classificationMode: ClassificationMode.All,
  minFaceSize: 0.1,
  enableTracking: false,
});
```

## Notes

- `processImage()` is Android/iOS only.
- Contour detection returns contours for up to 5 faces.
- Disable face tracking when processing non-consecutive still images.
- No camera permissions needed (processes static images only).

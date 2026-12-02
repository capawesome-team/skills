# MLKit Object Detection

Unofficial Capacitor plugin for ML Kit Object Detection and Tracking. Detects and classifies objects in an image on the device.

**Package:** `@capacitor-mlkit/object-detection`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/object-detection/

## Installation

On iOS the plugin supports only CocoaPods, because the ML Kit SDK does not support Swift Package Manager (SPM). Check before the install:

- If `ios/App/Podfile` exists, the project uses CocoaPods. Go on.
- If `ios/App/CapApp-SPM/Package.swift` exists, the project uses SPM and this plugin cannot be added on iOS. Tell the user and do not install the plugin before the user decides how to go on.

```bash
npm install @capacitor-mlkit/object-detection
npx cap sync
```

## Configuration

### Android

No configuration required.

Optional `android/variables.gradle` variable: `mlkitObjectDetectionVersion` (default: `17.0.2`).

### iOS

Set the deployment target in `ios/App/Podfile` to at least `15.5`:

```ruby
platform :ios, '15.5'
```

## Usage

```typescript
import { ObjectDetection } from '@capacitor-mlkit/object-detection';

const { detectedObjects } = await ObjectDetection.processImage({
  path: 'path/to/image.jpg',
  shouldEnableClassification: true,
  shouldEnableMultipleObjects: true,
});
for (const object of detectedObjects) {
  console.log(object.boundingBox, object.trackingId, object.labels);
}
```

## Notes

- `processImage()` is only available on Android and iOS; the Web platform is not supported by the underlying ML Kit SDK.
- `shouldEnableClassification` (default `false`) adds coarse labels (`Fashion good`, `Food`, `Home good`, `Place`, `Plant`).
- `shouldEnableMultipleObjects` (default `false`) enables detection of up to five objects per image.

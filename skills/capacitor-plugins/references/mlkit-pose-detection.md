# MLKit Pose Detection

Unofficial Capacitor plugin for ML Kit Pose Detection. Detects the pose of a person in an image as 33 skeletal landmarks on the device.

**Package:** `@capacitor-mlkit/pose-detection`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/pose-detection/

## Installation

On iOS the plugin supports only CocoaPods, because the ML Kit SDK does not support Swift Package Manager (SPM). Check before the install:

- If `ios/App/Podfile` exists, the project uses CocoaPods. Go on.
- If `ios/App/CapApp-SPM/Package.swift` exists, the project uses SPM and this plugin cannot be added on iOS. Tell the user and do not install the plugin before the user decides how to go on.

```bash
npm install @capacitor-mlkit/pose-detection
npx cap sync
```

## Configuration

### Android

No configuration required.

Optional `android/variables.gradle` variables:

- `mlkitPoseDetectionVersion` (default: `18.0.0-beta5`)
- `mlkitPoseDetectionAccurateVersion` (default: `18.0.0-beta5`)

### iOS

Set the deployment target in `ios/App/Podfile` to at least `15.5`:

```ruby
platform :ios, '15.5'
```

## Usage

```typescript
import { PoseDetection, PerformanceMode } from '@capacitor-mlkit/pose-detection';

const { poses } = await PoseDetection.processImage({
  path: 'path/to/image.jpg',
  performanceMode: PerformanceMode.Base,
});
for (const pose of poses) {
  console.log(pose.landmarks); // 33 landmarks
}
```

## Notes

- The underlying ML Kit Pose Detection API is in **beta**.
- `processImage()` is only available on Android and iOS; the Web platform is not supported by the underlying ML Kit SDK.
- Returns at most one pose per image. `PerformanceMode.Accurate` is slower but more precise than `PerformanceMode.Base` (default).

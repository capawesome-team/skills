# MLKit Selfie Segmentation

Unofficial Capacitor plugin for ML Kit Selfie Segmentation. Separates person from background.

**Package:** `@capacitor-mlkit/selfie-segmentation`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/selfie-segmentation/

## Installation

On iOS the plugin supports only CocoaPods, because the ML Kit SDK does not support Swift Package Manager (SPM). Check before the install:

- If `ios/App/Podfile` exists, the project uses CocoaPods. Go on.
- If `ios/App/CapApp-SPM/Package.swift` exists, the project uses SPM and this plugin cannot be added on iOS. Tell the user and do not install the plugin before the user decides how to go on.

```bash
npm install @capacitor-mlkit/selfie-segmentation
npx cap sync
```

## Configuration

### Android

Optional `android/variables.gradle` variable: `mlkitSelfieSegmentationVersion` (default: `16.0.0-beta6`).

### iOS

Set the deployment target in `ios/App/Podfile` to at least `15.5`:

```ruby
platform :ios, '15.5'
```

## Usage

```typescript
import { SelfieSegmentation } from '@capacitor-mlkit/selfie-segmentation';

const { path } = await SelfieSegmentation.processImage({
  path: 'path/to/image.jpg',
  confidence: 0.7,
});
```

## Notes

- `processImage()` is Android/iOS only.
- Options: `width`, `height` (scale), `confidence` (default: 0.9).
- The result has the `path` of the segmented image file and its `width` and `height`.
- SDK version is still beta.

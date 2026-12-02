# MLKit Image Labeling

Unofficial Capacitor plugin for ML Kit Image Labeling. Detects labels for objects, places, and activities in an image on the device.

**Package:** `@capacitor-mlkit/image-labeling`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/image-labeling/

## Installation

On iOS the plugin supports only CocoaPods, because the ML Kit SDK does not support Swift Package Manager (SPM). Check before the install:

- If `ios/App/Podfile` exists, the project uses CocoaPods. Go on.
- If `ios/App/CapApp-SPM/Package.swift` exists, the project uses SPM and this plugin cannot be added on iOS. Tell the user and do not install the plugin before the user decides how to go on.

```bash
npm install @capacitor-mlkit/image-labeling
npx cap sync
```

## Configuration

### Android

No configuration required.

Optional `android/variables.gradle` variable: `mlkitImageLabelingVersion` (default: `17.0.9`).

### iOS

Set the deployment target in `ios/App/Podfile` to at least `15.5`:

```ruby
platform :ios, '15.5'
```

## Usage

```typescript
import { ImageLabeling } from '@capacitor-mlkit/image-labeling';

const { labels } = await ImageLabeling.processImage({
  path: 'path/to/image.jpg',
  confidenceThreshold: 0.5,
});
for (const label of labels) {
  console.log(label.text, label.confidence);
}
```

## Notes

- `processImage()` is only available on Android and iOS; the Web platform is not supported by the underlying ML Kit SDK.
- `confidenceThreshold` (default `0.5`) filters out labels below the given confidence.
- Uses the default on-device model with 400+ labels; no model download required.

# MLKit Text Recognition

Unofficial Capacitor plugin for ML Kit Text Recognition. Recognizes text in an image on the device, grouped into blocks, lines, and elements.

**Package:** `@capacitor-mlkit/text-recognition`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/text-recognition/

## Installation

On iOS the plugin supports only CocoaPods, because the ML Kit SDK does not support Swift Package Manager (SPM). Check before the install:

- If `ios/App/Podfile` exists, the project uses CocoaPods. Go on.
- If `ios/App/CapApp-SPM/Package.swift` exists, the project uses SPM and this plugin cannot be added on iOS. Tell the user and do not install the plugin before the user decides how to go on.

```bash
npm install @capacitor-mlkit/text-recognition
npx cap sync
```

## Configuration

### Android

No configuration required.

Optional `android/variables.gradle` variables (default `16.0.1` each):

- `mlkitTextRecognitionVersion` (Latin)
- `mlkitTextRecognitionChineseVersion`
- `mlkitTextRecognitionDevanagariVersion`
- `mlkitTextRecognitionJapaneseVersion`
- `mlkitTextRecognitionKoreanVersion`

### iOS

Set the deployment target in `ios/App/Podfile` to at least `15.5`:

```ruby
platform :ios, '15.5'
```

## Usage

```typescript
import { TextRecognition, Script } from '@capacitor-mlkit/text-recognition';

const { text, blocks } = await TextRecognition.processImage({
  path: 'path/to/image.jpg',
  script: Script.Latin,
});
console.log(text, blocks);
```

## Notes

- `processImage()` is only available on Android and iOS; the Web platform is not supported by the underlying ML Kit SDK.
- Supported scripts: `Latin`, `Chinese`, `Devanagari`, `Japanese`, `Korean` (default `Latin`).
- The plugin bundles one model per script. Each model adds several megabytes to the app size.

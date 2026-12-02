# MLKit Digital Ink Recognition

Unofficial Capacitor plugin for ML Kit Digital Ink Recognition. Recognizes handwritten text and hand-drawn shapes from stroke coordinates on the device.

**Package:** `@capacitor-mlkit/digital-ink-recognition`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/digital-ink-recognition/

## Installation

On iOS the plugin supports only CocoaPods, because the ML Kit SDK does not support Swift Package Manager (SPM). Check before the install:

- If `ios/App/Podfile` exists, the project uses CocoaPods. Go on.
- If `ios/App/CapApp-SPM/Package.swift` exists, the project uses SPM and this plugin cannot be added on iOS. Tell the user and do not install the plugin before the user decides how to go on.

```bash
npm install @capacitor-mlkit/digital-ink-recognition
npx cap sync
```

## Configuration

### Android

No configuration required.

Optional `android/variables.gradle` variable: `mlkitDigitalInkRecognitionVersion` (default: `19.0.0`).

### iOS

Set the deployment target in `ios/App/Podfile` to at least `15.5`:

```ruby
platform :ios, '15.5'
```

## Usage

```typescript
import { DigitalInkRecognition } from '@capacitor-mlkit/digital-ink-recognition';
import type { Stroke } from '@capacitor-mlkit/digital-ink-recognition';

await DigitalInkRecognition.downloadModel({ languageTag: 'en-US' });

const strokes: Stroke[] = [{ points: [{ x: 100, y: 50, t: Date.now() }] }];

const { candidates } = await DigitalInkRecognition.recognize({
  languageTag: 'en-US',
  strokes,
  writingArea: { width: 300, height: 100 },
});
console.log(candidates[0]?.text);

const { languageTags } = await DigitalInkRecognition.getDownloadedModels();
await DigitalInkRecognition.deleteDownloadedModel({ languageTag: 'en-US' });
```

## Notes

- All methods are Android/iOS only.
- The plugin renders nothing. Capture the strokes with a drawing surface of the app, for example a canvas with pointer events. Each point is `{ x, y, t }` with `t` as a timestamp in milliseconds.
- A per-language model must be downloaded before recognition. Languages are raw BCP-47 tags (e.g. `en-US`).
- Use the shape model tag `zxx-Zsym-x-autodraw` to recognize hand-drawn shapes, or `zxx-Zsym-x-emoji` for emojis.
- `recognize()` throws `ErrorCode.ModelNotDownloaded` if the model is missing and `ErrorCode.UnsupportedLanguageTag` for unknown tags.

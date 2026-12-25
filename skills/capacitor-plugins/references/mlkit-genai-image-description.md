# MLKit GenAI Image Description

Unofficial Capacitor plugin for ML Kit GenAI Image Description. Generates a natural-language description of an image on the device via Gemini Nano.

**Package:** `@capacitor-mlkit/genai-image-description`

**Platforms:** Android
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/genai-image-description.md

## Installation

```bash
npm install @capacitor-mlkit/genai-image-description@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. This plugin has no version for Capacitor 7 or older.

## Configuration

### Android

No configuration required.

### iOS

Not supported. The plugin ships no iOS code. On iOS every method rejects with the error code `UNIMPLEMENTED`, also `addListener()` and `removeAllListeners()`. Call the plugin only on Android. On the Web the methods reject as unimplemented.

## Usage

```typescript
import { GenAiImageDescription, FeatureStatus } from '@capacitor-mlkit/genai-image-description';

const { featureStatus } = await GenAiImageDescription.checkFeatureStatus();
if (featureStatus === FeatureStatus.Downloadable) {
  await GenAiImageDescription.addListener('downloadProgress', (event) => console.log(event.totalBytesDownloaded));
  await GenAiImageDescription.downloadFeature();
}

await GenAiImageDescription.addListener('inferenceProgress', (event) => console.log(event.text));
const { description } = await GenAiImageDescription.describeImage({ path: 'file:///path/to/image.jpg' });
console.log(description);
```

## Notes

- The underlying ML Kit GenAI Image Description API is in **beta**.
- Powered by Gemini Nano via Android AICore. Requires a Gemini-Nano-capable device with a locked bootloader; unsupported devices report `FeatureStatus.Unavailable`.
- The feature model must be downloaded once via `downloadFeature()`; track progress with the `downloadProgress` event and stream partial output with `inferenceProgress`.
- Descriptions are only available in English.

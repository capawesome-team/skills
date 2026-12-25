# MLKit GenAI Proofreading

Unofficial Capacitor plugin for ML Kit GenAI Proofreading. Corrects grammar and spelling in short text on the device via Gemini Nano.

**Package:** `@capacitor-mlkit/genai-proofreading`

**Platforms:** Android
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/genai-proofreading.md

## Installation

```bash
npm install @capacitor-mlkit/genai-proofreading@9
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
import { GenAiProofreading, FeatureStatus, InputType, Language } from '@capacitor-mlkit/genai-proofreading';

const options = { inputType: InputType.Keyboard, language: Language.English };

const { featureStatus } = await GenAiProofreading.checkFeatureStatus(options);
if (featureStatus === FeatureStatus.Downloadable) {
  await GenAiProofreading.addListener('downloadProgress', (event) => console.log(event.totalBytesDownloaded));
  await GenAiProofreading.downloadFeature(options);
}

await GenAiProofreading.addListener('inferenceProgress', (event) => console.log(event.text));
const { results } = await GenAiProofreading.proofread({ text: 'Capacitor is an open source natvie runtime.', ...options });
console.log(results); // sorted by confidence, highest first
```

## Notes

- The underlying ML Kit GenAI Proofreading API is in **beta**.
- Powered by Gemini Nano via Android AICore. Requires a Gemini-Nano-capable device with a locked bootloader; unsupported devices report `FeatureStatus.Unavailable`.
- The feature model must be downloaded once via `downloadFeature()`; track progress with the `downloadProgress` event and stream partial output with `inferenceProgress`.
- `inputType` (`Keyboard`/`Voice`) and `language` (`English`, `French`, `German`, `Italian`, `Japanese`, `Korean`, `Spanish`) configure proofreading.

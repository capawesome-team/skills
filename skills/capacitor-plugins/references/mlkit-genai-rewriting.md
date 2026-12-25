# MLKit GenAI Rewriting

Unofficial Capacitor plugin for ML Kit GenAI Rewriting. Rewrites text in a different style or tone on the device via Gemini Nano.

**Package:** `@capacitor-mlkit/genai-rewriting`

**Platforms:** Android
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/genai-rewriting.md

## Installation

```bash
npm install @capacitor-mlkit/genai-rewriting@9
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
import { GenAiRewriting, FeatureStatus, Language, OutputType } from '@capacitor-mlkit/genai-rewriting';

const options = { language: Language.English, outputType: OutputType.Professional };

const { featureStatus } = await GenAiRewriting.checkFeatureStatus(options);
if (featureStatus === FeatureStatus.Downloadable) {
  await GenAiRewriting.addListener('downloadProgress', (event) => console.log(event.totalBytesDownloaded));
  await GenAiRewriting.downloadFeature(options);
}

await GenAiRewriting.addListener('inferenceProgress', (event) => console.log(event.text));
const { results } = await GenAiRewriting.rewrite({ text: 'hey can we meet later', ...options });
console.log(results); // sorted by confidence, highest first
```

## Notes

- The underlying ML Kit GenAI Rewriting API is in **beta**.
- Powered by Gemini Nano via Android AICore. Requires a Gemini-Nano-capable device with a locked bootloader; unsupported devices report `FeatureStatus.Unavailable`.
- The feature model must be downloaded once via `downloadFeature()`; track progress with the `downloadProgress` event and stream partial output with `inferenceProgress`.
- `outputType` styles: `Elaborate`, `Emojify`, `Shorten`, `Friendly`, `Professional`, `Rephrase`. Input should stay under ~256 tokens.

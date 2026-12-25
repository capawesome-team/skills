# MLKit GenAI Summarization

Unofficial Capacitor plugin for ML Kit GenAI Summarization. Summarizes text into bullet points on the device via Gemini Nano.

**Package:** `@capacitor-mlkit/genai-summarization`

**Platforms:** Android
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/genai-summarization.md

## Installation

```bash
npm install @capacitor-mlkit/genai-summarization@9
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
import { GenAiSummarization, FeatureStatus, InputType, Language, OutputType } from '@capacitor-mlkit/genai-summarization';

const options = { inputType: InputType.Article, language: Language.English, outputType: OutputType.ThreeBullets };

const { featureStatus } = await GenAiSummarization.checkFeatureStatus(options);
if (featureStatus === FeatureStatus.Downloadable) {
  await GenAiSummarization.addListener('downloadProgress', (event) => console.log(event.totalBytesDownloaded));
  await GenAiSummarization.downloadFeature(options);
}

await GenAiSummarization.addListener('inferenceProgress', (event) => console.log(event.text));
const { summary } = await GenAiSummarization.summarize({ text: '...', ...options });
console.log(summary);
```

## Notes

- The underlying ML Kit GenAI Summarization API is in **beta**.
- Powered by Gemini Nano via Android AICore. Requires a Gemini-Nano-capable device with a locked bootloader; unsupported devices report `FeatureStatus.Unavailable`.
- The feature model must be downloaded once via `downloadFeature()`; track progress with the `downloadProgress` event and stream partial output with `inferenceProgress`.
- `inputType` (`Article`/`Conversation`), `language` (`English`/`Japanese`/`Korean`), and `outputType` (one/two/three bullets) configure the summary. Input should stay under ~4,000 tokens.

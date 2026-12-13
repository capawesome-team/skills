# MLKit GenAI Prompt

Unofficial Capacitor plugin for the ML Kit GenAI Prompt API. Runs on-device text and multimodal prompts through Gemini Nano.

**Package:** `@capacitor-mlkit/genai-prompt`

**Platforms:** Android
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/genai-prompt/

## Installation

```bash
npm install @capacitor-mlkit/genai-prompt@9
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
import { GenAiPrompt, FeatureStatus } from '@capacitor-mlkit/genai-prompt';

const { featureStatus } = await GenAiPrompt.checkFeatureStatus();
if (featureStatus === FeatureStatus.Downloadable) {
  await GenAiPrompt.addListener('downloadProgress', (event) => console.log(event.totalBytesDownloaded));
  await GenAiPrompt.downloadFeature();
}

await GenAiPrompt.addListener('inferenceProgress', (event) => console.log(event.text));
const { text } = await GenAiPrompt.generateContent({ prompt: 'Write a short poem about the sea.' });
console.log(text);
```

## Notes

- The underlying ML Kit GenAI Prompt API is in **beta**.
- Powered by Gemini Nano via Android AICore. Requires a Gemini-Nano-capable device with a locked bootloader; unsupported devices report `FeatureStatus.Unavailable`.
- The feature model must be downloaded once via `downloadFeature()`; track progress with the `downloadProgress` event and stream partial output with `inferenceProgress`.
- Supports an optional `imagePath` for multimodal prompts. Prompts should stay under ~4,000 tokens; output is not moderated. Validated for English and Korean.
- `generateContent()` also takes the optional `temperature`, `topK` and `maxOutputTokens`. Avoid use cases that need more than 256 output tokens.

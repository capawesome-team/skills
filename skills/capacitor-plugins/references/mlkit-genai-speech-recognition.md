# MLKit GenAI Speech Recognition

Unofficial Capacitor plugin for ML Kit GenAI Speech Recognition. Transcribes speech from the microphone on the device via Gemini Nano.

**Package:** `@capacitor-mlkit/genai-speech-recognition`

**Platforms:** Android
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/genai-speech-recognition.md

## Installation

```bash
npm install @capacitor-mlkit/genai-speech-recognition@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. This plugin has no version for Capacitor 7 or older.

## Configuration

### Android

The basic recognition mode requires API level 31 or higher.

The `android.permission.RECORD_AUDIO` permission is declared automatically by the plugin — no manual `AndroidManifest.xml` entry is needed.

### iOS

Not supported. The plugin ships no iOS code. On iOS every method rejects with the error code `UNIMPLEMENTED`, also `addListener()` and `removeAllListeners()`. Call the plugin only on Android. On the Web the methods reject as unimplemented.

## Usage

```typescript
import { GenAiSpeechRecognition, FeatureStatus, RecognitionMode } from '@capacitor-mlkit/genai-speech-recognition';

const options = { locale: 'en-US', mode: RecognitionMode.Basic };

const { featureStatus } = await GenAiSpeechRecognition.checkFeatureStatus(options);
if (featureStatus === FeatureStatus.Downloadable) {
  await GenAiSpeechRecognition.addListener('downloadProgress', (event) => console.log(event.totalBytesDownloaded));
  await GenAiSpeechRecognition.downloadFeature(options);
}

await GenAiSpeechRecognition.addListener('partialResult', (event) => console.log('partial', event.text));
await GenAiSpeechRecognition.addListener('finalResult', (event) => console.log('final', event.text));
await GenAiSpeechRecognition.addListener('error', (event) => console.error(event.message));

await GenAiSpeechRecognition.startRecognition(options); // auto-requests microphone permission
// later:
await GenAiSpeechRecognition.stopRecognition();
```

## Notes

- The underlying ML Kit GenAI Speech Recognition API is in **beta**. The API surface and behavior may change with breaking changes.
- Powered by Gemini Nano via Android AICore. Requires a Gemini-Nano-capable device with a locked bootloader; unsupported devices report `FeatureStatus.Unavailable`.
- `RecognitionMode.Advanced` (GenAI model) is limited to a few devices (e.g. Pixel 10); `RecognitionMode.Basic` uses the traditional model and needs API level 31+.
- `startRecognition()` auto-requests the microphone permission; you can also manage it via `checkPermissions()` / `requestPermissions()`. Results stream through `partialResult` / `finalResult`, and failures through the `error` event.

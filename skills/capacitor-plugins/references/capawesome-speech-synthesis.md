# Speech Synthesis

Synthesize speech from text (text-to-speech) with voice selection, pitch, rate, and volume control.

**Package:** `@capawesome-team/capacitor-speech-synthesis`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/speech-synthesis.md
**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-speech-synthesis@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

No configuration required for this plugin.

## Usage

### Speak text

```typescript
import { SpeechSynthesis, QueueStrategy } from '@capawesome-team/capacitor-speech-synthesis';

const { utteranceId } = await SpeechSynthesis.speak({
  language: 'en-US',
  pitch: 1.0,
  queueStrategy: QueueStrategy.Add,
  rate: 1.0,
  text: 'Hello, World!',
  volume: 1.0,
});

// Wait for the utterance to finish
await new Promise(resolve => {
  void SpeechSynthesis.addListener('end', event => {
    if (event.utteranceId === utteranceId) {
      resolve();
    }
  });
});
```

### Synthesize to file

```typescript
import { SpeechSynthesis, QueueStrategy } from '@capawesome-team/capacitor-speech-synthesis';

const { path, utteranceId } = await SpeechSynthesis.synthesizeToFile({
  language: 'en-US',
  text: 'Hello, World!',
  queueStrategy: QueueStrategy.Add,
});
// The file at `path` is available after the 'end' event fires.
```

### Pause, resume, and cancel

```typescript
import { SpeechSynthesis } from '@capawesome-team/capacitor-speech-synthesis';

await SpeechSynthesis.pause();
await SpeechSynthesis.resume();
await SpeechSynthesis.cancel();
```

### Get available voices and languages

```typescript
import { SpeechSynthesis } from '@capawesome-team/capacitor-speech-synthesis';

const { languages } = await SpeechSynthesis.getLanguages();
const { voices } = await SpeechSynthesis.getVoices();
// Each voice has: id, name, language, gender (iOS), isNetworkConnectionRequired
```

## Notes

- `speak()` options: `text`, `language` (BCP-47), `voiceId`, `pitch` (default 1.0), `rate` (default 1.0), `volume` (default 1.0), `queueStrategy` (`Add` or `Flush`), `audioSessionCategory` (iOS only).
- `synthesizeToFile()` is only available on Android and iOS.
- `pause()` and `resume()` are only available on iOS and Web. On the Web they reject with the error code `UNAVAILABLE` when the browser does not support speech synthesis.
- Events: `boundary`, `end`, `error`, `start`. Each event includes an `utteranceId`.
- `initialize()` can be called to warm up the engine before first use (Android/iOS).
- `isAvailable()`, `isLanguageAvailable()`, and `isVoiceAvailable()` check platform capabilities. Each resolves with `{ isAvailable }`. `isSpeaking()` tells whether speech is running.
- `activateAudioSession()` and `deactivateAudioSession()` are deprecated. The audio session is managed automatically. Use the `audioSessionCategory` option of `speak()` instead (iOS only).
- Compatible with the Audio Player, Audio Recorder, and Speech Recognition plugins.

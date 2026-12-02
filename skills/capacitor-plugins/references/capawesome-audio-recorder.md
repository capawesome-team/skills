# Audio Recorder

Capacitor plugin for audio recording using the device's microphone.

**Package:** `@capawesome-team/capacitor-audio-recorder`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/audio-recorder/

**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-audio-recorder
npx cap sync
```

## Configuration

### Android

#### Proguard

If using Proguard, add to `android/app/proguard-rules.pro`:

```
-keep class io.capawesome.capacitorjs.plugins.** { *; }
```

### iOS

#### Background Audio (optional)

To record audio in the background, the `Background Modes` capability must be enabled with `Audio, AirPlay, and Picture in Picture`. Add to `ios/App/App/Info.plist`:

```xml
<key>UIBackgroundModes</key>
<array>
    <string>audio</string>
</array>
```

If the `UIBackgroundModes` array already exists, add only the `<string>audio</string>` entry to it.

#### Privacy Descriptions

Add to `ios/App/App/Info.plist`:

```xml
<key>NSMicrophoneUsageDescription</key>
<string>We need access to your microphone to record audio.</string>
```

## Usage

### Start and stop recording

```typescript
import { AudioRecorder } from '@capawesome-team/capacitor-audio-recorder';

await AudioRecorder.startRecording({
  bitRate: 192000,
  sampleRate: 44100
});

const { blob, uri, duration } = await AudioRecorder.stopRecording();
// blob is available on Web, uri on Android/iOS
```

### Save the recording to a custom location (Android and iOS)

```typescript
import { AudioRecorder } from '@capawesome-team/capacitor-audio-recorder';
import { Directory, Filesystem } from '@capacitor/filesystem';

const { uri } = await Filesystem.getUri({
  directory: Directory.Data,
  path: 'recordings/my-recording.aac'
});
await AudioRecorder.startRecording({ uri });
```

### Pause and resume recording

```typescript
await AudioRecorder.pauseRecording();  // Android SDK 24+, iOS, Web
await AudioRecorder.resumeRecording(); // Android SDK 24+, iOS, Web
```

### Cancel recording

```typescript
await AudioRecorder.cancelRecording();
```

### Check recording status

```typescript
const { status } = await AudioRecorder.getRecordingStatus();
// status: 'INACTIVE' | 'RECORDING' | 'PAUSED'
```

### Permissions

```typescript
const { recordAudio } = await AudioRecorder.checkPermissions();
const { recordAudio } = await AudioRecorder.requestPermissions();
```

### Event listeners

```typescript
await AudioRecorder.addListener('recordingError', (event) => {
  console.error('Recording error:', event.message);
});

await AudioRecorder.addListener('recordingStopped', (event) => {
  console.log('Recording stopped:', event.uri);
});
```

## Notes

- Records audio in AAC format.
- `bitRate` default is 192000 bytes/s (Android and iOS only).
- `sampleRate` default is 44100 Hz (Android and iOS only).
- Without the `uri` option, the recording is saved to a temporary location in the cache directory.
- iOS-specific options: `audioSessionMode` and `audioSessionCategoryOptions` for fine-grained audio session control, and `autoResumeAfterInterruption` (default `false`) to resume after an interruption such as a phone call.
- Events: `recordingError` (iOS only), `recordingPaused`, `recordingResumed`, `recordingStopped`.

# Audio Recorder

Capacitor plugin for audio recording using the device's microphone.

**Package:** `@capawesome-team/capacitor-audio-recorder`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/audio-recorder.md

**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-audio-recorder@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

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

const { blob, uri, durationMs } = await AudioRecorder.stopRecording();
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

### Limit the recording duration

```typescript
import { AudioRecorder } from '@capawesome-team/capacitor-audio-recorder';

// Stop the recording automatically after 10 minutes
await AudioRecorder.startRecording({ durationLimitMs: 10 * 60 * 1000 });
```

### Pause and resume recording

```typescript
await AudioRecorder.pauseRecording();
await AudioRecorder.resumeRecording();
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
await AudioRecorder.addListener('recordingFailed', (event) => {
  console.error('Recording failed:', event.message);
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
- `durationMs` in the result of `stopRecording()` and in the `recordingStopped` event is the duration of the recorded audio in milliseconds on all platforms.
- `durationLimitMs` stops the recording automatically after the given duration of recorded audio in milliseconds. Paused time does not count. When the limit is reached, the `recordingStopped` event is emitted with the recorded audio. The default `0` means no limit.
- iOS-specific options: `audioSessionMode` and `audioSessionCategoryOptions` for fine-grained audio session control, and `autoResumeAfterInterruption` (default `true`) to resume after an interruption such as a phone call. The system resumes the recording only if it indicates that resuming is appropriate. Otherwise the recording stays paused. Set the option to `false` to keep the recording paused.
- Events: `recordingFailed`, `recordingPaused`, `recordingResumed`, `recordingStopped`.
- `recordingFailed` is emitted on Android, iOS and Web. It always means that the recording is cancelled. The status is `INACTIVE` and no audio is available.
- `recordingStopped` is emitted when the recording is stopped by `stopRecording()` or by the `durationLimitMs` limit. It is not emitted when the recording is cancelled or paused or when it fails.
- On the Web, when the browser cannot record audio, `cancelRecording()`, `checkPermissions()`, `getRecordingStatus()`, `pauseRecording()`, `requestPermissions()`, `resumeRecording()`, `startRecording(...)` and `stopRecording()` reject with the error code `UNAVAILABLE`.

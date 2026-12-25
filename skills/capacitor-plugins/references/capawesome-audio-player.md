# Audio Player

Capacitor plugin to play audio with background support, playlists and system media controls.

**Package:** `@capawesome-team/capacitor-audio-player`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/audio-player.md

**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-audio-player@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Android

#### Variables

Optionally define in `android/variables.gradle`:

- `$androidxMedia3ExoPlayerVersion` version of `androidx.media3:media3-exoplayer` (default: `1.11.1`)
- `$androidxMedia3SessionVersion` version of `androidx.media3:media3-session` (default: `1.11.1`)

#### Media Session (optional)

Only needed for the system media controls (the `metadata` option of `play(...)`). Add the service **inside** the `application` tag in `android/app/src/main/AndroidManifest.xml`:

```xml
<service
    android:name="io.capawesome.capacitorjs.plugins.audioplayer.AudioPlayerService"
    android:exported="false"
    android:foregroundServiceType="mediaPlayback">
    <intent-filter>
        <action android:name="androidx.media3.session.MediaSessionService" />
    </intent-filter>
</service>
```

Add the permissions before or after the `application` tag:

```xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />
```

#### Notification Icons (optional)

To use custom icons in the media notification, add the icons to `android/app/src/main/res/drawable/` (white pixels on a transparent background) and set the resource names without file extension in `capacitor.config.ts`:

```ts
/// <reference types="@capawesome-team/capacitor-audio-player" />

import { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  plugins: {
    AudioPlayer: {
      seekBackwardIcon: "ic_seek_backward",
      seekForwardIcon: "ic_seek_forward",
      smallIcon: "ic_notification",
    },
  },
};

export default config;
```

All three config keys are Android only. If a resource is not found, the default Media3 icon is used.

### iOS

#### Background Audio (optional)

To play audio in the background, the `Background Modes` capability must be enabled with `Audio, AirPlay, and Picture in Picture`. Add to `ios/App/App/Info.plist`:

```xml
<key>UIBackgroundModes</key>
<array>
    <string>audio</string>
</array>
```

If the `UIBackgroundModes` array already exists, add only the `<string>audio</string>` entry to it.

## Usage

### Play audio from a web asset or a remote URL

```typescript
import { AudioPlayer } from '@capawesome-team/capacitor-audio-player';

await AudioPlayer.play({
  src: '/assets/audio.mp3',
  loop: false,
  volume: 100,
  position: 0
});
```

### Play audio from a native file

```typescript
import { AudioPlayer } from '@capawesome-team/capacitor-audio-player';
import { Filesystem, Directory } from '@capacitor/filesystem';

const { uri } = await Filesystem.getUri({
  directory: Directory.Documents,
  path: 'audio.mp3',
});
await AudioPlayer.play({ uri, loop: false, volume: 100, position: 0 });
```

### Play a playlist

```typescript
import { AudioPlayer, RepeatMode } from '@capawesome-team/capacitor-audio-player';

await AudioPlayer.play({
  tracks: [
    { src: '/assets/track1.mp3' },
    { src: '/assets/track2.mp3' },
  ],
  startIndex: 0,
});

await AudioPlayer.addListener('trackChange', (event) => {
  console.log('Track changed to index:', event.index);
});

await AudioPlayer.skipToNextTrack();
await AudioPlayer.skipToPreviousTrack();
await AudioPlayer.seekTo({ index: 1, position: 0 }); // Jump to a track
const { index } = await AudioPlayer.getCurrentTrackIndex();

await AudioPlayer.addTracks({ tracks: [{ src: '/assets/track3.mp3' }] });
await AudioPlayer.removeTrack({ index: 0 });
await AudioPlayer.setRepeatMode({ mode: RepeatMode.All });
```

### Show the playback in the system media controls

```typescript
import { AudioPlayer } from '@capawesome-team/capacitor-audio-player';

await AudioPlayer.play({
  src: 'https://example.com/episode.mp3',
  metadata: {
    album: 'Podcast',
    artist: 'Capawesome',
    artworkSource: 'https://example.com/artwork.png',
    title: 'Episode 12',
  },
  // Optional: show seek buttons instead of previous and next track buttons
  seekBackwardOffset: 15000,
  seekForwardOffset: 30000,
});

await AudioPlayer.addListener('playbackStateChanged', (event) => {
  console.log('Playback state changed to:', event.state);
});
```

### Playback controls

```typescript
await AudioPlayer.pause();
await AudioPlayer.resume();
await AudioPlayer.stop();
await AudioPlayer.seekTo({ position: 30_000 }); // 30 seconds
await AudioPlayer.setVolume({ volume: 50 });
await AudioPlayer.setRate({ rate: 1.5 });

const { position } = await AudioPlayer.getCurrentPosition();
const { duration } = await AudioPlayer.getDuration();
const { isPlaying } = await AudioPlayer.isPlaying();
```

### Listen for stop event

```typescript
await AudioPlayer.addListener('stop', () => {
  console.log('Audio stopped');
});
```

## Notes

- `src` supports web asset paths and remote URLs on all platforms.
- `uri` supports native file paths (Android and iOS only).
- `blob` is only available on Web.
- Priority: `blob` > `uri` > `src`.
- Volume range is 0-100 (default: 100).
- Playback rate range 0.5-2.0 recommended (available on Android, iOS and Web).
- On Android, the `androidx.media3:media3-exoplayer` library adds the `WAKE_LOCK` permission to the app manifest and holds a wake lock during playback by default.
- `RepeatMode` values: `All`, `None`, `One`. `PlaybackState` values: `Paused`, `Playing`, `Stopped`.
- The system media controls on Android need the Media Session service and permissions from the Configuration section. On iOS the controls on the lock screen and in the Control Center are rendered by the system and cannot be customized.
- When calling `play()` shortly after `stop()`, pass `{ deactivateAudioSession: false }` to `stop()` to avoid `CoreMediaErrorDomain -16042` errors on iOS.

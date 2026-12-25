# Media Session

Capacitor plugin to interact with media controllers, volume keys, and media buttons. Display metadata on lock screen and notification controls.

**Package:** `@capawesome-team/capacitor-media-session`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/media-session.md
**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-media-session@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

### Android

#### Variables

Optional variable in `android/variables.gradle`:

- `$androidMediaVersion` version of `androidx.media:media` (default: `1.8.0`)

## Configuration

All options are Android only. Each value is the name of a drawable resource without the `R.drawable.` prefix and without the file extension. If the resource is not found, the default icon is used.

| Prop                | Type     | Icon in the media notification | Default                        | Since |
| ------------------- | -------- | ------------------------------ | ------------------------------ | ----- |
| `smallIcon`         | `string` | Small icon                     | `"ic_media_play"`              | 8.1.0 |
| `playIcon`          | `string` | Play action                    | `"ic_media_play"`              | 8.4.0 |
| `pauseIcon`         | `string` | Pause action                   | `"ic_media_pause"`             | 8.4.0 |
| `stopIcon`          | `string` | Stop action                    | `"ic_menu_close_clear_cancel"` | 8.4.0 |
| `nextTrackIcon`     | `string` | Next track action              | `"ic_media_next"`              | 8.4.0 |
| `previousTrackIcon` | `string` | Previous track action          | `"ic_media_previous"`          | 8.4.0 |
| `seekForwardIcon`   | `string` | Seek forward action            | `"ic_media_ff"`                | 8.4.0 |
| `seekBackwardIcon`  | `string` | Seek backward action           | `"ic_media_rew"`               | 8.4.0 |

In `capacitor.config.ts`:

```typescript
import type { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  plugins: {
    MediaSession: {
      smallIcon: 'ic_notification', // Matches ic_notification.png
      seekBackwardIcon: 'ic_seek_backward_15', // Matches ic_seek_backward_15.png
      seekForwardIcon: 'ic_seek_forward_15', // Matches ic_seek_forward_15.png
    },
  },
};

export default config;
```

For custom icons, add the files to `android/app/src/main/res/drawable/` (single-color white with transparent background). Density folders such as `drawable-mdpi` and `drawable-hdpi` also work. Then run `npx cap sync`.

The action icons only change the media notification on Android. On iOS the system renders the controls on the lock screen and in the Control Center, and they cannot be customized.

## Usage

### Set Metadata

```typescript
import { MediaSession } from '@capawesome-team/capacitor-media-session';

await MediaSession.setMetadata({
  title: 'Test Song',
  artist: 'My Awesome Artist',
  album: 'My Awesome Album',
  artwork: [
    { src: 'https://example.com/cover-512x512.png', sizes: '512x512', type: 'image/png' },
  ],
});
```

### Register Action Handlers and Listen for Actions

```typescript
import { MediaSession, MediaSessionAction, MediaSessionPlaybackState } from '@capawesome-team/capacitor-media-session';

await MediaSession.registerActionHandler({ action: MediaSessionAction.Play });
await MediaSession.registerActionHandler({ action: MediaSessionAction.Pause });
await MediaSession.registerActionHandler({ action: MediaSessionAction.SeekTo });
await MediaSession.registerActionHandler({ action: MediaSessionAction.Stop });

MediaSession.addListener('action', async (event) => {
  switch (event.action) {
    case MediaSessionAction.Play:
      await MediaSession.setPlaybackState({
        playbackState: MediaSessionPlaybackState.Playing,
      });
      break;
    case MediaSessionAction.Pause:
      await MediaSession.setPlaybackState({
        playbackState: MediaSessionPlaybackState.Paused,
      });
      break;
  }
});
```

### Set Position State

```typescript
await MediaSession.setPositionState({
  duration: 180,
  playbackRate: 1.0,
  position: 30,
});
```

## Key Methods

- `setMetadata()`: Set title, artist, album, and artwork.
- `registerActionHandler()` / `unregisterActionHandler()`: Register/unregister media action handlers.
- `setPlaybackState()`: Set state to `None`, `Paused`, or `Playing`.
- `setPositionState()`: Set duration, playback rate, and current position (in seconds).
- `setSeekOffset()`: Set `seekBackwardOffset` and `seekForwardOffset` in seconds for the `SeekBackward` and `SeekForward` actions (default `10`, Android and iOS only, since 8.3.0).
- `setCameraActive()` / `setMicrophoneActive()`: Web only. On Android and iOS they reject with the error code `UNIMPLEMENTED`. On the Web they reject with `UNAVAILABLE` if the browser does not support them.
- `addListener('action', ...)`: Listen for media action events (play, pause, seek, stop, etc.). The event carries `seekOffset` for `SeekBackward` and `SeekForward`, and `seekTime` for `SeekTo`.

## Notes

- The media session only responds to an action if a handler is registered for it.
- Artwork is only available on iOS and Web.
- Actions like `SkipAd`, `ToggleMicrophone`, `ToggleCamera`, `HangUp`, etc. are Web only.
- Uses MediaSession API on Android and MPNowPlayingInfoCenter on iOS.
- Always unregister action handlers when no longer needed.

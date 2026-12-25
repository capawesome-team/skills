# Haptics

Trigger haptic feedback: impacts, notifications, selection changes, custom patterns, and vibration.

**Package:** `@capawesome/capacitor-haptics`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/haptics.md

## Installation

```bash
npm install @capawesome/capacitor-haptics@0.3
npx cap sync
```

This installs version 0.3, the version for Capacitor 9. In a Capacitor 8 project, use `@0.2`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Android

The plugin already declares the `android.permission.VIBRATE` permission in its manifest, so no additional configuration is required.

## Usage

```typescript
import { Haptics, ImpactStyle, NotificationType } from '@capawesome/capacitor-haptics';

// On a device without haptic feedback, the other methods reject with `UNAVAILABLE`.
const { isAvailable } = await Haptics.isAvailable();
if (isAvailable) {
  await Haptics.impact({ style: ImpactStyle.Medium });
  await Haptics.notification({ type: NotificationType.Success });
  await Haptics.vibrate({ duration: 500 }); // `duration` in ms, Android/Web only. Default: 300.
}
```

The following examples leave out this check to keep them short.

```typescript
// Selection session (e.g. a scrolling picker). Plays no feedback on Web.
await Haptics.selectionStart();
await Haptics.selectionChanged();
await Haptics.selectionEnd();

// Custom pattern (iOS Core Haptics, approximated on Android and Web). All times in milliseconds.
await Haptics.playPattern({
  events: [
    { time: 0, intensity: 1, sharpness: 0.8 }, // Transient tap.
    { time: 200, intensity: 0.6, sharpness: 0.4 },
    { time: 400, intensity: 0.8, duration: 500 }, // Continuous.
  ],
});
```

```typescript
import { HapticParameter, Haptics } from '@capawesome/capacitor-haptics';

// iOS only: a parameter curve changes the intensity or sharpness of the whole pattern over time.
await Haptics.playPattern({
  events: [
    { time: 0, intensity: 1, sharpness: 0.3, duration: 1000 },
    { time: 1000, intensity: 1, sharpness: 0.9 },
  ],
  parameterCurves: [
    {
      parameter: HapticParameter.Intensity,
      controlPoints: [
        { time: 0, value: 0.1 },
        { time: 1000, value: 1 },
      ],
    },
  ],
});
```

```typescript
import {
  AndroidHapticFeedbackType,
  AndroidHapticPrimitiveType,
  Haptics,
} from '@capawesome/capacitor-haptics';

// Android only: semantic haptic feedback that respects the user's settings.
await Haptics.performAndroidHapticFeedback({ type: AndroidHapticFeedbackType.Confirm });

// Android 12+ only: a composition of haptic primitives.
await Haptics.playAndroidComposition({
  primitives: [
    { type: AndroidHapticPrimitiveType.Tick, scale: 0.5 },
    { type: AndroidHapticPrimitiveType.Click, delay: 50 },
  ],
});
```

Enum values: `ImpactStyle`: `Light`, `Medium`, `Heavy`, `Soft`, `Rigid`. `NotificationType`: `Success`, `Warning`, `Error`. `AndroidHapticFeedbackType`: `ClockTick`, `Confirm`, `ContextClick`, `KeyboardTap`, `LongPress`, `Reject`, `ToggleOff`, `ToggleOn`, `VirtualKey`. `AndroidHapticPrimitiveType`: `Click`, `LowTick`, `QuickFall`, `QuickRise`, `SlowRise`, `Spin`, `Thud`, `Tick`. `HapticParameter`: `Intensity`, `Sharpness`. `ErrorCode`: `PlaybackFailed` (`'PLAYBACK_FAILED'`).

## Notes

- On a device without haptic feedback, `impact(...)`, `notification(...)`, `playPattern(...)`, `selectionStart()`, `selectionChanged()`, `selectionEnd()`, `vibrate(...)`, `performAndroidHapticFeedback(...)` and `playAndroidComposition(...)` reject with the error code `UNAVAILABLE`. This is the case on every iPad, on Android devices without a vibrator (common for tablets) and in browsers without the Vibration API. Call `isAvailable()` once and skip the haptics calls if it resolves with `isAvailable: false`, or catch `UNAVAILABLE`.
- `playPattern(...)`: `HapticEvent.intensity` (0-1) is required. `sharpness` (0-1, default 0.5) is iOS-only. `duration` (milliseconds) makes the event continuous rather than a transient tap. `time` is the relative start in milliseconds. On Android intensity is only respected on devices with amplitude control. On iOS it requires a device with haptic event playback (a Taptic Engine) or the call rejects as unavailable.
- `parameterCurves` is iOS-only. A curve holds at most 16 control points. `Intensity` values range from `0` to `1`, `Sharpness` values from `-1` to `1`.
- `vibrate({ duration })`: the duration is only respected on Android and Web. On iOS a system vibration with a fixed duration is played.
- `selectionStart()`, `selectionChanged()`, and `selectionEnd()` play no feedback on Web.
- `performAndroidHapticFeedback(...)` is Android-only. Several types fall back to another effect on older Android versions (e.g. `ToggleOn`/`ToggleOff` fall back to `ClockTick` on Android 13 and older, `Confirm` to `ContextClick` and `Reject` to `LongPress` on Android 10 and older).
- `playAndroidComposition(...)` is only available on Android 12+ and needs a device with haptic primitive support. Otherwise the call rejects as unavailable. `delay` is in milliseconds (default `0`), `scale` is between `0` and `1` (default `1`).

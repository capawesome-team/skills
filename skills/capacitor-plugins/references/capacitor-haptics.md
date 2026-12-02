# Haptics

Physical feedback through touch or vibration.

**Package:** `@capacitor/haptics`

**Platforms:** Android, iOS
**Documentation:** https://capacitorjs.com/docs/apis/haptics

## Installation

```bash
npm install @capacitor/haptics@8
npx cap sync
```

This installs version 8, the version for Capacitor 8. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@7` for Capacitor 7 and `@6` for Capacitor 6. Without a version, npm installs version 9, which fails in a Capacitor 8 project.

## Usage

```typescript
import { Haptics, ImpactStyle, NotificationType } from '@capacitor/haptics';

await Haptics.impact({ style: ImpactStyle.Heavy });
await Haptics.notification({ type: NotificationType.Success });
await Haptics.vibrate({ duration: 500 });
await Haptics.selectionStart();
await Haptics.selectionChanged();
await Haptics.selectionEnd();
```

## Notes

- `ImpactStyle`: Heavy, Medium, Light.
- `NotificationType`: Success, Warning, Error.
- `vibrate()` takes an optional `duration` in milliseconds (default `300`).
- Devices without Taptic Engine or Vibrator execute calls silently.

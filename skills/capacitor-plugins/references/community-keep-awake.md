# Keep Awake

Prevent devices from dimming or locking the screen.

**Package:** `@capacitor-community/keep-awake`

**Platforms:** Android, iOS, Web
**Documentation:** https://github.com/capacitor-community/keep-awake

## Installation

```bash
npm install @capacitor-community/keep-awake@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`.

## Usage

```typescript
import { KeepAwake } from '@capacitor-community/keep-awake';

await KeepAwake.keepAwake();
await KeepAwake.allowSleep();

const { isSupported } = await KeepAwake.isSupported();
const { isKeptAwake } = await KeepAwake.isKeptAwake();
```

## Notes

- `keepAwake()` prevents the device from dimming the screen; `allowSleep()` reverses it.
- `isSupported()` checks whether keep-awake is supported on the current platform.
- `isKeptAwake()` checks whether the screen is currently being kept awake.
- No configuration required.

# Root Detection

Detect rooted and jailbroken devices, emulators/simulators, and developer mode.

**Package:** `@capawesome/capacitor-root-detection`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/root-detection.md

## Installation

```bash
npm install @capawesome/capacitor-root-detection@0.2
npx cap sync
```

This installs version 0.2, the version for Capacitor 9. In a Capacitor 8 project, use `@0.1`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Android

No configuration is required.

### iOS

#### Application Queries Schemes

`isRooted()` checks whether the `cydia://` URL scheme can be opened as part of its jailbreak heuristics. This step is optional — if the scheme is not added, `isRooted()` still works but skips the URL scheme check. To enable it, add the `cydia` scheme to the `LSApplicationQueriesSchemes` array in `ios/App/App/Info.plist`:

```xml
<key>LSApplicationQueriesSchemes</key>
<array>
  <string>cydia</string>
</array>
```

## Usage

### Detect root/jailbreak, emulator, and developer mode

```typescript
import { RootDetection } from '@capawesome/capacitor-root-detection';

const { rooted } = await RootDetection.isRooted();
const { emulator } = await RootDetection.isEmulator();
const { enabled } = await RootDetection.isDeveloperModeEnabled(); // Android only
```

## Notes

- These are **best-effort, client-side** checks that can be bypassed or spoofed by a determined attacker with control over a rooted/jailbroken device. Never rely on this plugin as the sole security measure.
- For **server-verifiable** device and app integrity, use the App Integrity plugin (Play Integrity API on Android, App Attest on iOS).
- `isDeveloperModeEnabled()` is only available on Android.
- `isRooted()` maps to root detection on Android and jailbreak detection on iOS; `isEmulator()` maps to emulator detection on Android and simulator detection on iOS.

# Accelerometer

Capture acceleration force along the x, y, and z axes with real-time measurements and event listeners.

**Package:** `@capawesome-team/capacitor-accelerometer`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/accelerometer.md

**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-accelerometer@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### iOS

#### Privacy Descriptions

Add to `ios/App/App/Info.plist`:

```xml
<key>NSMotionUsageDescription</key>
<string>The app needs to access the motion activity.</string>
```

## Usage

### Get a single measurement

```typescript
import { Accelerometer } from '@capawesome-team/capacitor-accelerometer';

const measurement = await Accelerometer.getMeasurement();
console.log('X:', measurement.x);
console.log('Y:', measurement.y);
console.log('Z:', measurement.z);
```

### Continuous measurement updates

```typescript
import { Accelerometer } from '@capawesome-team/capacitor-accelerometer';

await Accelerometer.addListener('measurement', (event) => {
  console.log('X:', event.x, 'Y:', event.y, 'Z:', event.z);
});

await Accelerometer.startMeasurementUpdates();

// Later, stop updates:
await Accelerometer.stopMeasurementUpdates();
await Accelerometer.removeAllListeners();
```

### Check and request permissions

```typescript
import { Accelerometer } from '@capawesome-team/capacitor-accelerometer';

const status = await Accelerometer.checkPermissions();
if (status.accelerometer !== 'granted') {
  await Accelerometer.requestPermissions();
}
```

### Check availability

```typescript
import { Accelerometer } from '@capawesome-team/capacitor-accelerometer';

const { isAvailable } = await Accelerometer.isAvailable();
```

## Notes

- Acceleration values are measured in G's (gravitational force).
- The `measurement` event listener requires calling `startMeasurementUpdates()` to begin emitting events.
- Call `stopMeasurementUpdates()` to stop receiving events.
- On a device without an accelerometer, `getMeasurement()`, `startMeasurementUpdates()`, `stopMeasurementUpdates()`, `checkPermissions()` and `requestPermissions()` reject with the error code `UNAVAILABLE`. Call `isAvailable()` first.

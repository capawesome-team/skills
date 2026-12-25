# Gyroscope

Read the device's gyroscope sensor (rotation rate around the x, y, and z axes).

**Package:** `@capawesome/capacitor-gyroscope`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/gyroscope.md

## Installation

```bash
npm install @capawesome/capacitor-gyroscope@0.2
npx cap sync
```

This installs version 0.2, the version for Capacitor 9. In a Capacitor 8 project, use `@0.1`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Android

No additional configuration is required.

### iOS

#### Privacy Descriptions

Add the `NSMotionUsageDescription` key to `ios/App/App/Info.plist`:

```xml
<key>NSMotionUsageDescription</key>
<string>The app needs to access the motion activity.</string>
```

## Usage

### Get a single measurement

```typescript
import { Gyroscope } from '@capawesome/capacitor-gyroscope';

const { x, y, z } = await Gyroscope.getMeasurement();
```

### Continuous measurement updates

```typescript
import { Gyroscope } from '@capawesome/capacitor-gyroscope';

await Gyroscope.addListener('measurement', measurement => {
  console.log(measurement.x, measurement.y, measurement.z);
});
await Gyroscope.startMeasurementUpdates();
// Later:
await Gyroscope.stopMeasurementUpdates();
await Gyroscope.removeAllListeners();
```

### Availability and permissions

```typescript
import { Gyroscope } from '@capawesome/capacitor-gyroscope';

const { isAvailable } = await Gyroscope.isAvailable();
let status = await Gyroscope.checkPermissions();
if (status.gyroscope !== 'granted') {
  status = await Gyroscope.requestPermissions();
}
```

## Notes

- Rotation rate values `x`, `y`, and `z` are in radians per second (rad/s).
- `getMeasurement()` returns the most recent measurement from the sensor.
- On an Android or iOS device without a gyroscope, all methods except `isAvailable()` reject with the error code `UNAVAILABLE`. On Web, `checkPermissions()` and `requestPermissions()` reject with `UNAVAILABLE` in a browser without the Gyroscope API. Call `isAvailable()` first or handle `UNAVAILABLE`.
- The permission status (`status.gyroscope`) can be `'prompt'`, `'prompt-with-rationale'`, `'granted'`, `'denied'`, or `'limited'`.

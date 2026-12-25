# Thermal State

Read the device thermal state and react before the OS throttles your app.

**Package:** `@capawesome/capacitor-thermal-state`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/thermal-state.md

## Installation

```bash
npm install @capawesome/capacitor-thermal-state@0.2
npx cap sync
```

This installs version 0.2, the version for Capacitor 9. In a Capacitor 8 project, use `@0.1`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Usage

### Read the thermal state and listen for changes

```typescript
import { ThermalState } from '@capawesome/capacitor-thermal-state';

const { state } = await ThermalState.getThermalState(); // 'nominal' | 'fair' | 'serious' | 'critical'

await ThermalState.addListener('thermalStateChange', event => {
  console.log(event.state);
});

await ThermalState.removeAllListeners();
```

## Notes

- The thermal state is one of `nominal`, `fair`, `serious`, or `critical`. Use it to progressively reduce your app's workload (e.g. lower the frame rate, pause prefetching, defer background/ML work) before the OS throttles it.
- **Android requires API level 29 (Android 10) or newer.** On older versions, `getThermalState()` rejects as unavailable and the `thermalStateChange` event is never emitted.
- Android mapping: `THERMAL_STATUS_NONE` is `nominal`, `THERMAL_STATUS_LIGHT` is `fair`, `THERMAL_STATUS_MODERATE` is `serious`. `THERMAL_STATUS_SEVERE`, `THERMAL_STATUS_CRITICAL`, `THERMAL_STATUS_EMERGENCY` and `THERMAL_STATUS_SHUTDOWN` are all `critical`.
- The device is only observed while at least one listener is attached.
- On Web, all methods reject as unimplemented.

# Motion

Tracks accelerometer and device orientation (compass heading, etc.).

**Package:** `@capacitor/motion`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/motion

## Installation

```bash
npm install @capacitor/motion@8
npx cap sync
```

This installs version 8, the version for Capacitor 8. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@7` for Capacitor 7 and `@6` for Capacitor 6. Without a version, npm installs version 9, which fails in a Capacitor 8 project.

## Usage

The plugin uses Web APIs. On iOS, the permission must be requested from a user-initiated action, such as a button click, before a listener is added.

```typescript
import { PluginListenerHandle } from '@capacitor/core';
import { Motion } from '@capacitor/motion';

let accelHandler: PluginListenerHandle;

document.querySelector('#start-button')?.addEventListener('click', async () => {
  const requestPermission = (DeviceMotionEvent as any).requestPermission;
  if (typeof requestPermission === 'function') {
    const permission = await requestPermission();
    if (permission !== 'granted') {
      return;
    }
  }
  accelHandler = await Motion.addListener('accel', (event) => {
    console.log('Acceleration:', event.acceleration);
    console.log('Rotation:', event.rotationRate);
  });
});

const stopAcceleration = async () => {
  await accelHandler?.remove();
};
```

For the device orientation, use the `orientation` event and `DeviceOrientationEvent.requestPermission()`:

```typescript
Motion.addListener('orientation', (event) => {
  console.log('Orientation:', event.alpha, event.beta, event.gamma);
});
```

## Notes

- Events: `accel` (data of `DeviceMotionEvent`) and `orientation` (data of `DeviceOrientationEvent`).
- `Motion.removeAllListeners()` removes all listeners.

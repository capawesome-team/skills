# Geolocation

GPS position tracking with altitude, heading, and speed data.

**Package:** `@capacitor/geolocation`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/geolocation

## Installation

```bash
npm install @capacitor/geolocation@8
npx cap sync
```

This installs version 8, the version for Capacitor 8. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@7` for Capacitor 7 and `@6` for Capacitor 6. Without a version, npm installs version 9, which fails in a Capacitor 8 project.

## Configuration

### iOS

Add to `ios/App/App/Info.plist`. Both keys are required. The plugin does not track in the background, so the same text can be used for both:

```xml
<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string>Location access is required.</string>
<key>NSLocationWhenInUseUsageDescription</key>
<string>Location access is required.</string>
```

### Android

Add to `android/app/src/main/AndroidManifest.xml` before `<application>`:

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-feature android:name="android.hardware.location.gps" />
```

The `<uses-feature>` line is optional. Add it only if the app requires GPS to work. If the app only needs an approximate location, leave out `ACCESS_FINE_LOCATION` and request the location with `enableHighAccuracy: false`.

## Usage

```typescript
import { Geolocation } from '@capacitor/geolocation';

const status = await Geolocation.checkPermissions();
if (status.location !== 'granted') {
  await Geolocation.requestPermissions();
}

const position = await Geolocation.getCurrentPosition({ timeout: 10000 });
console.log(position.coords.latitude, position.coords.longitude);

const watchId = await Geolocation.watchPosition(
  { enableHighAccuracy: true },
  (position, err) => {
    console.log(position?.coords, err);
  },
);

await Geolocation.clearWatch({ id: watchId });
```

## Notes

- `requestPermissions()` is not available on Web. It throws if the system location services are disabled.
- Options: `enableHighAccuracy`, `timeout`, `maximumAge`, `minimumUpdateInterval` (Android only), `interval`, `enableLocationFallback` (Android).
- Since 8.0.0, `timeout` applies to all requests on Android and iOS. Use a higher `timeout` if requests time out.
- Native errors have codes from `OS-PLUG-GLOC-0002` to `OS-PLUG-GLOC-0018`, for example `OS-PLUG-GLOC-0003` when the permission was denied and `OS-PLUG-GLOC-0007` when location services are off.
- The plugin does not support background geolocation.

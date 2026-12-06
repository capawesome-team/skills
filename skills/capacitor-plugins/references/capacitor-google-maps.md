# Google Maps

Integrates Google Maps SDK into Capacitor applications.

**Package:** `@capacitor/google-maps`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/google-maps

## Installation

```bash
npm install @capacitor/google-maps@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

## Configuration

### API keys

Every platform (Android, iOS, Web) needs a Google Maps API key of an account with billing enabled. The user creates the keys in the [Google Cloud Console](https://console.cloud.google.com). Ask the user for them. Do not commit a key that the user wants to keep out of the repository.

### TypeScript

Set `skipLibCheck` to `true` in `tsconfig.json`:

```diff
 {
   "compilerOptions": {
+    "skipLibCheck": true
   }
 }
```

### iOS

Only for `enableCurrentLocation()`. Add to `ios/App/App/Info.plist`:

```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>Location access is required to show your position on the map.</string>
```

### Android

Add the API key inside the `<application>` tag of `android/app/src/main/AndroidManifest.xml`:

```xml
<meta-data android:name="com.google.android.geo.API_KEY" android:value="YOUR_API_KEY_HERE"/>
```

Only for location features. The permissions depend on the plugin version.

In version 9, `ACCESS_COARSE_LOCATION` alone is enough to show the current location on the map. Add before `<application>`:

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

Add `ACCESS_FINE_LOCATION` below it only if the app needs the precise location. Google Play asks for a declaration in the Play Console for an app that declares `ACCESS_FINE_LOCATION`. Tell the user before adding it:

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

In version 9, `enableCurrentLocation()` rejects when the app declares none of the two permissions.

In version 8 and older, add both lines before `<application>`.

Optional `android/variables.gradle` variables. The defaults depend on the plugin version:

| Variable | Default in version 9 | Default in version 8 |
| --- | --- | --- |
| `googleMapsPlayServicesVersion` | `20.1.0` | `19.2.0` |
| `googleMapsUtilsVersion` | `5.0.0` | `3.19.1` |
| `googleMapsKtxVersion` | `6.0.1` | `5.2.1` |
| `googleMapsUtilsKtxVersion` | `6.0.1` | `5.2.1` |
| `kotlinxCoroutinesVersion` | `1.11.0` | `1.10.2` |
| `androidxCoreKTXVersion` | not used | `1.17.0` |
| `kotlin_version` | not used | `2.2.20` |

### Angular

Allow the custom web component in the module (or standalone component) that uses the map:

```typescript
import { CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';

@NgModule({
  schemas: [CUSTOM_ELEMENTS_SCHEMA]
})
```

## Usage

Add the web component to the HTML and give it a size. The element has no width or height by itself.

```html
<capacitor-google-map id="map"></capacitor-google-map>
```

```css
capacitor-google-map {
  display: inline-block;
  width: 275px;
  height: 400px;
}
```

```typescript
import { GoogleMap } from '@capacitor/google-maps';

const map = await GoogleMap.create({
  id: 'my-map',
  element: document.getElementById('map')!,
  apiKey: 'YOUR_API_KEY',
  config: { center: { lat: 33.6, lng: -117.9 }, zoom: 8 },
});

const markerId = await map.addMarker({
  coordinate: { lat: 33.6, lng: -117.9 },
  title: 'My Location',
});

await map.setCamera({ coordinate: { lat: 33.6, lng: -117.9 } });
await map.setOnMarkerClickListener((event) => console.log(event));
await map.destroy();
```

## Notes

- Map renders beneath the entire webview on Android. Ensure transparency through all layers, for example on `ion-content` and the root `html` tag. Check this first if the map is not visible on Android.
- On iOS the map is rendered directly into the webview. No transparency is needed.
- In version 9, the Google Maps SDK on iOS depends on the package manager of the app. With Swift Package Manager the plugin uses Google Maps SDK 10.x. With CocoaPods (`ios/App/Podfile` exists) it uses Google Maps SDK 9.4.0. Google Maps SDK 10.x renders the map in dark mode when the device is in dark mode, so the map can look different between the two.
- Custom marker icons support PNG/JPG only (no SVG on native).
- Requires `<capacitor-google-map>` custom web component with explicit CSS sizing.
- The documentation has full examples for Angular, React, Vue and plain JavaScript.
- Other methods include `addMarkers()`, `enableClustering()`, `addPolygons()`, `addCircles()`, `addPolylines()`, `setMapType()`, `enableTrafficLayer()`, `enableCurrentLocation()` and `fitBounds()`.

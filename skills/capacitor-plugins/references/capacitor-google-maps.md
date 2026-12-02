# Google Maps

Integrates Google Maps SDK into Capacitor applications.

**Package:** `@capacitor/google-maps`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/google-maps

## Installation

```bash
npm install @capacitor/google-maps@8
npx cap sync
```

This installs version 8, the version for Capacitor 8. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@7` for Capacitor 7 and `@6` for Capacitor 6. Without a version, npm installs version 9, which fails in a Capacitor 8 project.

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

Only for location features. Add before `<application>`:

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

Optional `android/variables.gradle` variables:
- `googleMapsPlayServicesVersion` (default: `19.2.0`)
- `googleMapsUtilsVersion` (default: `3.19.1`)
- `googleMapsKtxVersion` (default: `5.2.1`)
- `googleMapsUtilsKtxVersion` (default: `5.2.1`)
- `kotlinxCoroutinesVersion` (default: `1.10.2`)
- `androidxCoreKTXVersion` (default: `1.17.0`)
- `kotlin_version` (default: `2.2.20`)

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
- Custom marker icons support PNG/JPG only (no SVG on native).
- Requires `<capacitor-google-map>` custom web component with explicit CSS sizing.
- The documentation has full examples for Angular, React, Vue and plain JavaScript.
- Other methods include `addMarkers()`, `enableClustering()`, `addPolygons()`, `addCircles()`, `addPolylines()`, `setMapType()`, `enableTrafficLayer()`, `enableCurrentLocation()` and `fitBounds()`.

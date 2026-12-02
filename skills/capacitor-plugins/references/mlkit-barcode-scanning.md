# MLKit Barcode Scanning

Unofficial Capacitor plugin for ML Kit Barcode Scanning. Scanning via camera or from static images with a customizable scanning view.

**Package:** `@capacitor-mlkit/barcode-scanning`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/barcode-scanning/

## Installation

On iOS the plugin supports only CocoaPods, because the ML Kit SDK does not support Swift Package Manager (SPM). Check before the install:

- If `ios/App/Podfile` exists, the project uses CocoaPods. Go on.
- If `ios/App/CapApp-SPM/Package.swift` exists, the project uses SPM and this plugin cannot be added on iOS. Tell the user and do not install the plugin before the user decides how to go on. For SPM, the Capawesome Barcode Scanner plugin is the alternative (see [capawesome-barcode-scanner.md](capawesome-barcode-scanner.md)).

```bash
npm install @capacitor-mlkit/barcode-scanning
npx cap sync
```

## Configuration

### Android

Add to `android/app/src/main/AndroidManifest.xml` before `<application>`:

```xml
<uses-permission android:name="android.permission.CAMERA" />
```

Add inside `<application>`:

```xml
<meta-data android:name="com.google.mlkit.vision.DEPENDENCIES" android:value="barcode_ui"/>
```

If the entry already exists for another ML Kit model, add `barcode_ui` to its comma-separated value, for example `android:value="face,barcode_ui"`.

Optional `android/variables.gradle` variables:
- `androidxCameraCamera2Version` (default: `1.5.2`)
- `androidxCameraCoreVersion` (default: `1.5.2`)
- `androidxCameraLifecycleVersion` (default: `1.5.2`)
- `androidxCameraViewVersion` (default: `1.5.2`)
- `listenableFutureVersion` (default: `1.0`)
- `mlkitBarcodeScanningVersion` (default: `17.3.0`)
- `playServicesCodeScannerVersion` (default: `16.1.0`)

### iOS

Set the deployment target in `ios/App/Podfile` to at least `15.5`:

```ruby
platform :ios, '15.5'
```

Add to `ios/App/App/Info.plist`:

```xml
<key>NSCameraUsageDescription</key>
<string>The app enables the scanning of various barcodes.</string>
```

### Web

The plugin uses the Barcode Detection API, which not all browsers support. Optional polyfill: `npm install barcode-detector` then `import "barcode-detector/polyfill";`

## Usage

### Continuous Scanning

```typescript
import { BarcodeScanner } from '@capacitor-mlkit/barcode-scanning';

document.querySelector('body')?.classList.add('barcode-scanner-active');

const listener = await BarcodeScanner.addListener('barcodesScanned', async (event) => {
  console.log(event.barcodes);
});
await BarcodeScanner.startScan();
```

To stop:

```typescript
document.querySelector('body')?.classList.remove('barcode-scanner-active');
await BarcodeScanner.removeAllListeners();
await BarcodeScanner.stopScan();
```

### Ready-to-Use Interface

Android and iOS only.

```typescript
import { BarcodeScanner, BarcodeFormat } from '@capacitor-mlkit/barcode-scanning';

const { available } = await BarcodeScanner.isGoogleBarcodeScannerModuleAvailable(); // Android only
if (!available) {
  await BarcodeScanner.installGoogleBarcodeScannerModule(); // Android only
}

const { barcodes } = await BarcodeScanner.scan({
  formats: [BarcodeFormat.QrCode],
});
```

### Scan from Image

```typescript
const { barcodes } = await BarcodeScanner.readBarcodesFromImage({
  path: '/path/to/image',
  formats: [BarcodeFormat.QrCode],
});
```

### Permissions

```typescript
const { camera } = await BarcodeScanner.checkPermissions();
if (camera !== 'granted') {
  await BarcodeScanner.requestPermissions();
}
```

## Notes

- Camera renders behind the WebView. Hide non-scanner UI via CSS:
  ```css
  body.barcode-scanner-active {
    visibility: hidden;
    --background: transparent;
    --ion-background-color: transparent;
  }
  .barcode-scanner-modal { visibility: visible; }
  ```
- The listener event is `barcodesScanned` (since 6.2.0). Its event has a `barcodes` array.
- `startScan()` needs the camera permission. `scan()` on Android needs no camera permission.
- `scan()` on Android requires the Google Barcode Scanner module. Check with `isGoogleBarcodeScannerModuleAvailable()` first. `installGoogleBarcodeScannerModule()` only starts the installation. The `googleBarcodeScannerModuleInstallProgress` event reports the progress.
- On Android, the system may destroy the app while the `scan()` interface is open. The result then arrives through the `appRestoredResult` event of `@capacitor/app` with `pluginId` `BarcodeScanner` and `methodName` `scan`.
- `readBarcodesFromImage()` takes `path` on Android and iOS. On Web it takes `blob` (since 7.4.0).
- Torch, zoom (`setZoomRatio()`, `getZoomRatio()`) and `openSettings()` are Android/iOS only.
- Supported formats: Aztec, Codabar, Code39, Code93, Code128, DataMatrix, Ean8, Ean13, Itf, Pdf417, QrCode, UpcA, UpcE.

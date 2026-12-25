# MLKit Barcode Scanning

Unofficial Capacitor plugin for ML Kit Barcode Scanning. Scanning via camera or from static images with a customizable scanning view.

**Package:** `@capacitor-mlkit/barcode-scanning`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/barcode-scanning.md

## Installation

On iOS, version 9 of the plugin supports CocoaPods and Swift Package Manager (SPM). Version 8 and older support CocoaPods only. In a Capacitor 8 project with SPM, the plugin is left out of the iOS app: tell the user this before the install and ask whether to go on. Check the iOS project before the install:

- `ios/App/Podfile` exists: the project uses CocoaPods. CocoaPods is the supported way to use this plugin on iOS, because Google ships ML Kit only for CocoaPods. Go on.
- `ios/App/CapApp-SPM/Package.swift` exists: the project uses SPM. Support for SPM is experimental. Google ships no Swift packages for ML Kit. With SPM the plugin loads ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of the plugin. Its binaries are rebuilt and changed by a third party and may stop working at any time. Tell the user this and install the plugin only after the user's yes. The Capawesome Barcode Scanner plugin supports SPM and needs no ML Kit on iOS (see [capawesome-barcode-scanner.md](capawesome-barcode-scanner.md)).
- No `ios/` directory exists and the user wants iOS: Capacitor creates new iOS projects with SPM by default. For the supported setup, add the iOS platform with CocoaPods: `npx cap add ios --packagemanager CocoaPods`. Do not do this if `package.json` lists a `@capacitor-firebase/*` plugin in version 9, because such an app must use SPM.

An app that also uses a Capacitor Firebase plugin (`@capacitor-firebase/*`) in version 9 must use SPM, because version 9 of the Capacitor Firebase plugins does not support CocoaPods. Such an app gets ML Kit through the experimental package above. The two build and run together without an extra step for the combination. This was tested with Firebase iOS SDK 13.3.0.

```bash
npm install @capacitor-mlkit/barcode-scanning@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, use `@7` or `@6`.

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
- `androidxCameraCamera2Version` (default: `1.7.0`)
- `androidxCameraCoreVersion` (default: `1.7.0`)
- `androidxCameraLifecycleVersion` (default: `1.7.0`)
- `androidxCameraViewVersion` (default: `1.7.0`)

### iOS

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

### Availability

```typescript
const { isAvailable } = await BarcodeScanner.isAvailable();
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
- The listener event is `barcodesScanned`. Its event has a `barcodes` array.
- `isAvailable()` resolves with `isAvailable: true` on Android and iOS if the device has a camera. On the Web it resolves with `true` if the `BarcodeDetector` API is available. Call it before a scan.
- On a device without a camera, for example the iOS Simulator, `checkPermissions()`, `requestPermissions()`, `startScan()` and the torch and zoom methods reject with the error code `UNAVAILABLE`.
- `startScan()` needs the camera permission. `scan()` on Android needs no camera permission.
- `scan()` on Android requires the Google Barcode Scanner module. Check with `isGoogleBarcodeScannerModuleAvailable()` first. `installGoogleBarcodeScannerModule()` only starts the installation. The `googleBarcodeScannerModuleInstallProgress` event reports the progress.
- On Android, the system may destroy the app while the `scan()` interface is open. The result then arrives through the `appRestoredResult` event of `@capacitor/app` with `pluginId` `BarcodeScanner` and `methodName` `scan`.
- `readBarcodesFromImage()` takes `path` on Android and iOS. On Web it takes `blob`.
- Torch, zoom (`setZoomRatio()`, `getZoomRatio()`) and `openSettings()` are Android/iOS only.
- The torch and zoom methods need an active scan. Call them after `startScan()` has resolved. Without an active scan, `isTorchAvailable()` resolves with `available: false`, and `enableTorch()`, `toggleTorch()` and `setZoomRatio()` reject.
- Supported formats: Aztec, Codabar, Code39, Code93, Code128, DataMatrix, Ean8, Ean13, Itf, Pdf417, QrCode, UpcA, UpcE.

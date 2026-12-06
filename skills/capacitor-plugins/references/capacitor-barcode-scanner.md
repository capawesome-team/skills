# Barcode Scanner

Barcode/QR scanning using Outsystems Barcode libs.

**Package:** `@capacitor/barcode-scanner`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/barcode-scanner

## Installation

```bash
npm install @capacitor/barcode-scanner@4
npx cap sync
```

This installs version 4, the version for Capacitor 9. The plugin has its own version numbers. Read the Capacitor major of the project from `@capacitor/core` in `package.json` and install the package of this table:

| Capacitor | Install |
| --- | --- |
| 9 | `@capacitor/barcode-scanner@4` |
| 8 | `@capacitor/barcode-scanner@latest-8` |
| 7 | `@capacitor/barcode-scanner@2` |
| 6 | `@capacitor/barcode-scanner@1` |

For Capacitor 8, never install `@3`. It can resolve to version 3.1.7, which needs Capacitor 9. That version was published by mistake and is deprecated. The tag `latest-8` points to the newest version 3 for Capacitor 8.

## Configuration

### Android

Minimum SDK 26. In a Capacitor 9 project there is nothing to change. `minSdkVersion` in `android/variables.gradle` is 26 there already. In a project with Capacitor 8 or older, 26 is higher than the default. Raise the value in `android/variables.gradle`. The diff shows the default of Capacitor 8 as the old value:

```diff
 ext {
-    minSdkVersion = 24
+    minSdkVersion = 26
 }
```

Two scanning libraries: `ZXING` supports all formats. `MLKIT` supports all except `MAXICODE`, `RSS_14`, `RSS_EXPANDED` and `UPC_EAN_EXTENSION`.

### iOS

Add to `ios/App/App/Info.plist`:

```xml
<key>NSCameraUsageDescription</key>
<string>Camera access is required to scan barcodes.</string>
```

## Usage

```typescript
import {
  CapacitorBarcodeScanner,
  CapacitorBarcodeScannerAndroidScanningLibrary,
  CapacitorBarcodeScannerCameraDirection,
  CapacitorBarcodeScannerTypeHint,
} from '@capacitor/barcode-scanner';

const result = await CapacitorBarcodeScanner.scanBarcode({
  hint: CapacitorBarcodeScannerTypeHint.QR_CODE,
  cameraDirection: CapacitorBarcodeScannerCameraDirection.BACK,
  android: {
    scanningLibrary: CapacitorBarcodeScannerAndroidScanningLibrary.ZXING,
  },
});
console.log(result.ScanResult, result.format);
```

## Notes

- `hint` is required. Use `CapacitorBarcodeScannerTypeHint.ALL` to scan any format.
- Supported formats: QR_CODE, AZTEC, CODABAR, CODE_39, CODE_93, CODE_128, DATA_MATRIX, MAXICODE, ITF, EAN_13, EAN_8, PDF_417, RSS_14, RSS_EXPANDED, UPC_A, UPC_E, UPC_EAN_EXTENSION.
- MAXICODE and UPC_EAN_EXTENSION unsupported on iOS. A `hint` with an unsupported format scans any format.
- iOS does not tell `UPC_A` and `EAN_13` apart. A `hint` with one of them scans both.
- Other options: `scanInstructions`, `scanButton`, `scanText`, `scanOrientation` (`PORTRAIT`, `LANDSCAPE`, `ADAPTIVE`), `web.showCameraSelection`, `web.scannerFPS`.
- With Android `targetSdk` 36 or higher, `scanOrientation` has no effect on large screens (tablets) on Android 16 and higher.

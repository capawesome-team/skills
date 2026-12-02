# Barcode Scanner

Barcode/QR scanning using Outsystems Barcode libs.

**Package:** `@capacitor/barcode-scanner`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/barcode-scanner

## Installation

```bash
npm install @capacitor/barcode-scanner@3
npx cap sync
```

This installs version 3, the version for Capacitor 8. Read the Capacitor major of the project from `@capacitor/core` in `package.json`. Use `@2` for Capacitor 7 and `@1` for Capacitor 6. Without a version, npm installs version 4, which fails in a Capacitor 8 project.

## Configuration

### Android

Minimum SDK 26. This is higher than the Capacitor default. In `android/variables.gradle`:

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
- With Android `targetSdk` 36, `scanOrientation` has no effect on large screens (tablets) on Android 16 and higher.

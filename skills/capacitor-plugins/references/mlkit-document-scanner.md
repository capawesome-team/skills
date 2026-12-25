# MLKit Document Scanner

Unofficial Capacitor plugin for ML Kit Document Scanner. Opens the ML Kit document scanning UI to capture and export documents as images or PDF.

**Package:** `@capacitor-mlkit/document-scanner`

**Platforms:** Android
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/document-scanner.md

## Installation

```bash
npm install @capacitor-mlkit/document-scanner@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7, use `@7`. This plugin has no version for Capacitor 6 or older.

## Configuration

### Android

No configuration required.

### iOS

Not supported. The plugin ships no iOS code. On iOS every method rejects with the error code `UNIMPLEMENTED`, also `addListener()` and `removeAllListeners()`. Call the plugin only on Android. On the Web the methods reject as unimplemented.

## Usage

```typescript
import { DocumentScanner, GoogleDocumentScannerModuleInstallState } from '@capacitor-mlkit/document-scanner';

const { available } = await DocumentScanner.isGoogleDocumentScannerModuleAvailable();
if (!available) {
  await DocumentScanner.addListener('googleDocumentScannerModuleInstallProgress', (event) => {
    if (event.state === GoogleDocumentScannerModuleInstallState.COMPLETED) {
      console.log('Module installed');
    }
  });
  await DocumentScanner.installGoogleDocumentScannerModule();
}

const { scannedImages, pdf } = await DocumentScanner.scanDocument({
  galleryImportAllowed: true,
  pageLimit: 5,
  resultFormats: 'JPEG_PDF',
  scannerMode: 'FULL',
});
console.log(scannedImages, pdf?.uri, pdf?.pageCount);
```

## Notes

- Android-only. Requires a device with at least 1.7 GB total RAM (otherwise rejects with an `UNSUPPORTED` error).
- The scanner models and UI are downloaded on demand by Google Play services; use `installGoogleDocumentScannerModule()` and the `googleDocumentScannerModuleInstallProgress` event to manage installation.
- `resultFormats` (`'JPEG' | 'PDF' | 'JPEG_PDF'`) and `scannerMode` (`'FULL' | 'BASE' | 'BASE_WITH_FILTER'`) are string-literal unions.
- The system may destroy the app while the scanner is open. The result then arrives through the `appRestoredResult` event of `@capacitor/app` with `pluginId` `DocumentScanner` and `methodName` `scanDocument`.
- For a document scanner on iOS, see the Capawesome Document Scanner plugin ([capawesome-document-scanner.md](capawesome-document-scanner.md)).

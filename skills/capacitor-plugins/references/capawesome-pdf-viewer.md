# PDF Viewer

Open a local PDF file in a fullscreen native viewer.

**Package:** `@capawesome/capacitor-pdf-viewer`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/pdf-viewer/

## Installation

```bash
npm install @capawesome/capacitor-pdf-viewer
npx cap sync
```

On Web, all methods reject as unimplemented. Browsers ship a built-in PDF viewer, so render a PDF with an `<iframe>` or `<object>` element instead.

## Configuration

### Android

#### Variables

This plugin uses the following project variable (defined in your app's `android/variables.gradle` file):

- `$androidPdfViewerVersion` version of `io.github.oothp:android-pdf-viewer` (default: `3.2.0-beta06`)

#### Share Button (optional)

Only needed if the `showShareButton` option is used. The directories that hold the PDF files must be listed in `android/app/src/main/res/xml/file_paths.xml`. If the file does not exist, create it with this content. If it exists, add the missing entries:

```xml
<?xml version="1.0" encoding="utf-8"?>
<paths xmlns:android="http://schemas.android.com/apk/res/android">
    <files-path name="files" path="." />
    <cache-path name="cache" path="." />
    <external-files-path name="external-files" path="." />
    <external-cache-path name="external-cache" path="." />
    <external-path name="external" path="." />
</paths>
```

## Usage

### Open and close

```typescript
import { PdfViewer } from '@capawesome/capacitor-pdf-viewer';

await PdfViewer.open({
  path: 'file:///data/user/0/.../cache/document.pdf',
  title: 'Invoice',
  page: 3, // 1-based. Default: 1
  showShareButton: true, // Default: false. Since 0.1.2
});

await PdfViewer.close();
```

### Open a password-protected PDF

```typescript
import { PdfViewer } from '@capawesome/capacitor-pdf-viewer';

await PdfViewer.open({
  path: 'file:///.../secret.pdf',
  password: 'secret',
});
```

### Listen for events

```typescript
import { PdfViewer } from '@capawesome/capacitor-pdf-viewer';

await PdfViewer.addListener('pageChange', ({ page }) => {
  console.log('Current page:', page);
});

await PdfViewer.addListener('closed', () => {
  console.log('Viewer closed');
});
```

## Notes

- Only local files are supported. Remote URLs must be downloaded first (e.g. Filesystem `downloadFile(...)`) and the local path passed to `open(...)`.
- Opening a new viewer while one is already open closes the previous one first.
- On Android, the underlying android-pdf-viewer library renders with Pdfium and bundles native libraries that add about 10-16 MB (uncompressed, across all ABIs) to your app. Publishing as an Android App Bundle ships only the current device's ABI, greatly reducing the download size. Text selection is not supported on Android.
- On iOS, the viewer uses PDFKit; no additional configuration is required.
- `ErrorCode` values: `FILE_NOT_FOUND`, `LOAD_FAILED`, `PASSWORD_INVALID`, `PASSWORD_REQUIRED`.

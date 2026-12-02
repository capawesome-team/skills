# File Transfer

File upload and download with progress tracking.

**Package:** `@capacitor/file-transfer`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/file-transfer

## Installation

```bash
npm install @capacitor/file-transfer@2
npx cap sync
```

This installs version 2, the version for Capacitor 8. Read the Capacitor major of the project from `@capacitor/core` in `package.json`. Use `@1` for Capacitor 7. Without a version, npm installs version 3, which fails in a Capacitor 8 project.

`path` must be a full file path. Get it with `@capacitor/filesystem` (see [capacitor-filesystem.md](capacitor-filesystem.md)):

```bash
npm install @capacitor/filesystem@8
npx cap sync
```

## Usage

```typescript
import { FileTransfer } from '@capacitor/file-transfer';
import { Directory, Filesystem } from '@capacitor/filesystem';

await FileTransfer.addListener('progress', (event) => {
  console.log(`${event.bytes} / ${event.contentLength}`);
});

const downloadTarget = await Filesystem.getUri({
  directory: Directory.Data,
  path: 'file.pdf',
});
const result = await FileTransfer.downloadFile({
  url: 'https://example.com/file.pdf',
  path: downloadTarget.uri,
  progress: true,
});

const uploadSource = await Filesystem.getUri({
  directory: Directory.Cache,
  path: 'photo.jpg',
});
await FileTransfer.uploadFile({
  url: 'https://example.com/upload',
  path: uploadSource.uri,
  progress: true,
});
```

## Notes

- Common options: `url`, `path`, `method` (default `GET` for download, `POST` for upload), `headers`, `params`, `readTimeout`/`connectTimeout` (default 60s), `progress` (default `false`), `disableRedirects`, `shouldEncodeUrlParams`.
- Upload-specific: `chunkedMode`, `mimeType`, `fileKey` (default `"file"`), `blob` (Web only).
- An upload uses `multipart/form-data` by default. If the server expects a raw stream, set the `Content-Type` header, for example `application/octet-stream`.
- On Web, `downloadFile()` returns the file as `blob`.
- An HTTP error status rejects the promise with code `OS-PLUG-FLTR-0010`. On Android and iOS, `error.data` has `httpStatus`, `headers` and `body`. Other error codes run from `OS-PLUG-FLTR-0004` to `OS-PLUG-FLTR-0011`.

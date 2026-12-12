# File Transfer

File upload and download with progress tracking.

**Package:** `@capacitor/file-transfer`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/file-transfer

## Installation

```bash
npm install @capacitor/file-transfer@3
npx cap sync
```

This installs version 3, the version for Capacitor 9. The plugin has its own version numbers. Read the Capacitor major of the project from `@capacitor/core` in `package.json` and install the package of this table:

| Capacitor | Install |
| --- | --- |
| 9 | `@capacitor/file-transfer@3` |
| 8 | `@capacitor/file-transfer@2` |
| 7 | `@capacitor/file-transfer@1` |

The plugin has no version for Capacitor 6.

`path` must be a full file path. Get it with `@capacitor/filesystem` (see [capacitor-filesystem.md](capacitor-filesystem.md)). Its major is the Capacitor major of the project. Use `@8` for Capacitor 8 and `@7` for Capacitor 7:

```bash
npm install @capacitor/filesystem@9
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

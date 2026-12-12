# File Handling Best Practices

Handle files efficiently in Capacitor apps without causing memory issues.

## The Core Problem

Loading files into the WebView as base64 strings or data URLs consumes excessive memory and can cause out-of-memory crashes, especially with large files (images, videos, PDFs). The WebView's JavaScript heap has limited memory.

## Best Practices

### Reading Files

**Do not** use the Filesystem plugin's `readFile()` to load large files as base64:

```typescript
// BAD — loads entire file into WebView memory as base64
const result = await Filesystem.readFile({ path: 'photo.jpg', directory: Directory.Data });
const base64 = result.data; // Large string in JS heap
```

**Instead**, use `Capacitor.convertFileSrc()` with the Fetch API to load files as blobs:

```typescript
import { Capacitor } from '@capacitor/core';
import { Filesystem, Directory } from '@capacitor/filesystem';

// Get the native file URI
const file = await Filesystem.getUri({ path: 'photo.jpg', directory: Directory.Data });

// Convert to a web-accessible URL
const webUrl = Capacitor.convertFileSrc(file.uri);

// Load as a blob (memory-efficient — uses disk backing automatically)
const response = await fetch(webUrl);
const blob = await response.blob();
```

### Displaying Files

Convert native file paths to web-accessible URLs using `Capacitor.convertFileSrc()`, then use as `src` attributes:

```typescript
import { Capacitor } from '@capacitor/core';

const webUrl = Capacitor.convertFileSrc(nativeFilePath);

// Set as image source
const img = document.querySelector('img');
img.src = webUrl;

// Or in a framework template
// Angular: <img [src]="webUrl">
// React: <img src={webUrl} />
// Vue: <img :src="webUrl">
```

This avoids loading the file content into JavaScript memory entirely.

### Downloading Files

Use the `@capacitor/file-transfer` plugin to write a download directly to device storage. `Filesystem.downloadFile()` is deprecated since version 7.1.0 of the Filesystem plugin in favor of this plugin. Do not use it in new code.

```bash
npm install @capacitor/file-transfer@3
npx cap sync
```

This installs version 3, the version for Capacitor 9. This plugin counts its versions in its own way, so its major is not the Capacitor major. Pick the version by the major version of `@capacitor/core` in `package.json`:

| Capacitor | Install |
| --------- | ------- |
| 9 | `@capacitor/file-transfer@3` |
| 8 | `@capacitor/file-transfer@2` |
| 7 | `@capacitor/file-transfer@1` |

The plugin has no version for Capacitor 6. Never install it without a version. Without one, npm installs the newest version, which only fits the newest Capacitor major.

If the install fails with a peer dependency conflict, the plugin version does not support the Capacitor version of the app. Read the supported range of a version with `npm view @capacitor/file-transfer@3 peerDependencies`.

```typescript
import { FileTransfer } from '@capacitor/file-transfer';
import { Filesystem, Directory } from '@capacitor/filesystem';

// First get the full file path using Filesystem
const fileInfo = await Filesystem.getUri({
  directory: Directory.Data,
  path: 'downloaded-file.pdf',
});

// Then use the FileTransfer plugin to download
await FileTransfer.downloadFile({
  url: 'https://example.com/large-file.pdf',
  path: fileInfo.uri,
  progress: true,
});

// Progress events
await FileTransfer.addListener('progress', (progress) => {
  console.log(`Downloaded ${progress.bytes} of ${progress.contentLength}`);
});
```

This bypasses the WebView completely — the native layer handles the download. If the server answers with an HTTP error, the promise is rejected with the error code `OS-PLUG-FLTR-0010`, and `error.data` holds the HTTP status and body.

To migrate existing code, replace `Filesystem.downloadFile({ url, path, directory })` with the two calls above: resolve the full path with `Filesystem.getUri(...)`, pass it to `FileTransfer.downloadFile(...)`, and listen for progress on `FileTransfer`.

For transfers that must continue while the app is in the background, with pause, resume and retries, use `@capawesome-team/capacitor-file-transfer`. It is a Premium SDK and needs a [Capawesome Cloud](https://capawesome.io/pricing/) plan.

### Uploading Files

For large files, upload from a file path with `FileTransfer.uploadFile(...)` of `@capacitor/file-transfer`, so the file never enters the WebView:

```typescript
import { FileTransfer } from '@capacitor/file-transfer';
import { Filesystem, Directory } from '@capacitor/filesystem';

const fileInfo = await Filesystem.getUri({ path: 'photo.jpg', directory: Directory.Data });

const result = await FileTransfer.uploadFile({
  url: 'https://api.example.com/upload',
  path: fileInfo.uri,
  chunkedMode: true,
});
console.log('Response code:', result.responseCode);
```

The upload uses `multipart/form-data` by default. If the server expects a raw stream, set the `Content-Type` header explicitly, for example to `application/octet-stream`.

Alternatively, use the Fetch API with `FormData` after reading the file as a blob:

```typescript
import { Capacitor } from '@capacitor/core';
import { Filesystem, Directory } from '@capacitor/filesystem';

const file = await Filesystem.getUri({ path: 'photo.jpg', directory: Directory.Data });
const webUrl = Capacitor.convertFileSrc(file.uri);

const response = await fetch(webUrl);
const blob = await response.blob();

const formData = new FormData();
formData.append('file', blob, 'photo.jpg');

await fetch('https://api.example.com/upload', {
  method: 'POST',
  body: formData,
});
```

### Opening Files

Use a file opener plugin to open files in external apps (e.g., PDF viewer, image gallery):

- `@capawesome-team/capacitor-file-opener` (recommended, free, supports Android, iOS and Web)
- `@capacitor-community/file-opener`

For plugin installation and configuration, use the `capacitor-plugins` skill.

### Picking Files

Use a file picker plugin to let the user select files without loading them into the WebView:

- `@capawesome/capacitor-file-picker` (recommended, free, supports Android, iOS and Web)

On Android and iOS the picker returns file paths. Convert them with `Capacitor.convertFileSrc()` for display, or load them as blobs with the Fetch API for upload. On the Web the picked file contains a `Blob` instance. Do not use the `readData` option for large files, because it loads the file content into the WebView.

For plugin installation and configuration, use the `capacitor-plugins` skill.

## Filesystem Directories

The `@capacitor/filesystem` plugin provides these directory constants:

| Directory | Description |
| --------- | ----------- |
| `Directory.Data` | App-private files. Deleted when the app is uninstalled. |
| `Directory.Documents` | iOS: the app's documents directory. Android: the public Documents folder, accessible to other apps. On Android 11 and newer the app can only access files it created there. |
| `Directory.Library` | iOS: the Library directory. Android: the directory holding application files, deleted on uninstall. |
| `Directory.LibraryNoCloud` | iOS: the Library directory excluded from iCloud backup. Since version 7.1.0. |
| `Directory.Cache` | For files that can be created again. The OS can clear it when the device runs low on memory. |
| `Directory.Temporary` | iOS: the temporary directory. Android: the app cache. Since version 7.1.0. |
| `Directory.External` | Android: app-owned persistent files on the shared storage. |
| `Directory.ExternalCache` | Android: the primary shared external cache. Since version 7.1.0. |
| `Directory.ExternalStorage` | Android: the primary shared storage. Only available on Android 9 and older. |

On Android 10 and older, `Directory.Documents` and `Directory.ExternalStorage` require the `READ_EXTERNAL_STORAGE` and `WRITE_EXTERNAL_STORAGE` permissions in `android/app/src/main/AndroidManifest.xml`.

## Summary

| Operation | Approach |
| --------- | -------- |
| Read large files | `convertFileSrc()` + `fetch()` as blob |
| Display images/videos | `convertFileSrc()` as `src` attribute |
| Download files | `FileTransfer.downloadFile()` of `@capacitor/file-transfer` |
| Upload files | `FileTransfer.uploadFile()`, or `convertFileSrc()` + `fetch()` blob + `FormData` |
| Open in external app | File opener plugin |
| Pick files | File picker plugin |

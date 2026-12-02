# File Viewer

Open files and preview media on mobile devices.

**Package:** `@capacitor/file-viewer`

**Platforms:** Android, iOS (no Web)
**Documentation:** https://capacitorjs.com/docs/apis/file-viewer

## Installation

```bash
npm install @capacitor/file-viewer@2
npx cap sync
```

This installs version 2, the version for Capacitor 8. Read the Capacitor major of the project from `@capacitor/core` in `package.json`. Use `@1` for Capacitor 7. Without a version, npm installs version 3, which fails in a Capacitor 8 project.

## Usage

```typescript
import { FileViewer } from '@capacitor/file-viewer';

await FileViewer.openDocumentFromLocalPath({ path: 'path/to/file.pdf' });
await FileViewer.openDocumentFromUrl({ url: 'https://example.com/document.pdf' });
await FileViewer.previewMediaContentFromUrl({ url: 'https://example.com/video.mp4' });
```

## Notes

- `openDocumentFromLocalPath()` needs the full absolute path to the file. Get it with a plugin such as `@capacitor/filesystem`.
- `openDocumentFromResources({ path })` opens an app resource file by its relative path.
- Media preview methods (`previewMediaContentFromLocalPath`, `previewMediaContentFromResources`, `previewMediaContentFromUrl`) are iOS-only. On Android, they fall back to standard document opening.
- Errors have codes from `OS-PLUG-FLVW-0004` to `OS-PLUG-FLVW-0013`, for example `OS-PLUG-FLVW-0010` on Android when no app can open the file.
- No Web support.

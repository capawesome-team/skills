# File Viewer

Open files and preview media on mobile devices.

**Package:** `@capacitor/file-viewer`

**Platforms:** Android, iOS (no Web)
**Documentation:** https://capacitorjs.com/docs/apis/file-viewer

## Installation

```bash
npm install @capacitor/file-viewer@3
npx cap sync
```

This installs version 3, the version for Capacitor 9. The plugin has its own version numbers. Read the Capacitor major of the project from `@capacitor/core` in `package.json` and install the package of this table:

| Capacitor | Install |
| --- | --- |
| 9 | `@capacitor/file-viewer@3` |
| 8 | `@capacitor/file-viewer@2` |
| 7 | `@capacitor/file-viewer@1` |

The plugin has no version for Capacitor 6.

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

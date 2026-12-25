# File Compressor

Capacitor plugin for image compression supporting PNG, JPEG, and WebP formats.

**Package:** `@capawesome-team/capacitor-file-compressor`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/file-compressor.md

**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-file-compressor@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

### Android

#### Variables

Optional variable in `android/variables.gradle`:

- `$androidxDocumentFileVersion` version of `androidx.documentfile:documentfile` (default: `1.1.0`)

## Usage

```typescript
import { FileCompressor } from '@capawesome-team/capacitor-file-compressor';

const compressImage = async () => {
  const { path } = await FileCompressor.compressImage({
    height: 1000,
    mimeType: 'image/jpeg',
    path: 'content://com.android.providers.downloads.documents/document/msf%3A1000000485',
    quality: 0.7,
    width: 1000,
  });
  return path;
};
```

## Key Options

- `path`: File path to compress (Android/iOS). Use `blob` on Web.
- `mimeType`: Output format (default: `'image/jpeg'`). Android and Web support `image/jpeg` and `image/webp`. iOS supports `image/jpeg` only.
- `quality`: Value from `0.0` (max compression) to `1.0` (least compression). Default: `0.6`.
- `width` / `height`: Target dimensions for the resulting image.

## Notes

- EXIF data is lost during compression.
- On Web, use `blob` instead of `path` for input/output.
- Returns `path` on Android/iOS, `blob` on Web.

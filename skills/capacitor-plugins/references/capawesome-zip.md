# Zip

Zip and unzip files and directories with support for password-based encryption.

**Package:** `@capawesome-team/capacitor-zip`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/zip.md
**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-zip@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

No configuration required for this plugin.

## Usage

### Unzip a file

```typescript
import { Zip } from '@capawesome-team/capacitor-zip';

await Zip.unzip({
  source: 'file:///path/to/archive.zip',
  destination: 'file:///path/to/output/',
  password: 'secret',
});
```

### Zip a file or directory

```typescript
import { Zip } from '@capawesome-team/capacitor-zip';

await Zip.zip({
  source: 'file:///path/to/directory/',
  destination: 'file:///path/to/archive.zip',
  password: 'secret',
});
```

## Notes

- Both `source` and `destination` use file URIs.
- The `password` parameter is optional; omit it for unencrypted archives.
- Compatible with the File Compressor plugin.
- On the Web, `zip(...)` and `unzip(...)` reject with the error code `UNIMPLEMENTED`.

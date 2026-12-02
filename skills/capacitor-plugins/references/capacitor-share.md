# Share

Share content through the system share sheet.

**Package:** `@capacitor/share`

**Platforms:** Android, iOS, Web (via Web Share API)
**Documentation:** https://capacitorjs.com/docs/apis/share

## Installation

```bash
npm install @capacitor/share@8
npx cap sync
```

This installs version 8, the version for Capacitor 8. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@7` for Capacitor 7 and `@6` for Capacitor 6. Without a version, npm installs version 9, which fails in a Capacitor 8 project.

## Usage

```typescript
import { Share } from '@capacitor/share';

await Share.share({
  title: 'Check this out',
  text: 'Really cool thing I found',
  url: 'https://example.com/',
  dialogTitle: 'Share with friends',
});

await Share.share({ files: ['file:///path/to/image.png'] });

const { value } = await Share.canShare();
```

## Notes

- `files` is an array of `file://` URLs. It is iOS/Android only.
- A single local file can also be shared through `url`.
- Each platform uses a different set of fields. Supply all of `title`, `text` and `url` where possible.
- `dialogTitle` is Android-only.
- Android: Only cache folder files shareable by default. For additional folders, configure `android/app/src/main/res/xml/file_paths.xml`.

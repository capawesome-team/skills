# Screen Reader

Access TalkBack/VoiceOver and text-to-speech for accessibility.

**Package:** `@capacitor/screen-reader`

**Platforms:** Android, iOS, Web (partial)
**Documentation:** https://capacitorjs.com/docs/apis/screen-reader

## Installation

```bash
npm install @capacitor/screen-reader@8
npx cap sync
```

This installs version 8, the version for Capacitor 8. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@7` for Capacitor 7 and `@6` for Capacitor 6. Without a version, npm installs version 9, which fails in a Capacitor 8 project.

## Usage

```typescript
import { ScreenReader } from '@capacitor/screen-reader';

const { value: isActive } = await ScreenReader.isEnabled();
await ScreenReader.speak({ value: 'Hello World', language: 'en' });

ScreenReader.addListener('stateChange', ({ value }) => {
  console.log('Screen reader active:', value);
});
```

## Notes

- `isEnabled()` and the `stateChange` event are not available on Web.
- `language` parameter (ISO 639-1) is Android-only.

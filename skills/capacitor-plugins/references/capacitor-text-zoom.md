# Text Zoom

Change WebView text size for visual accessibility.

**Package:** `@capacitor/text-zoom`

**Platforms:** Android, iOS
**Documentation:** https://capacitorjs.com/docs/apis/text-zoom

## Installation

```bash
npm install @capacitor/text-zoom@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

## Usage

```typescript
import { TextZoom } from '@capacitor/text-zoom';

const { value: currentZoom } = await TextZoom.get();
const { value: preferred } = await TextZoom.getPreferred();
await TextZoom.set({ value: 1.5 });
```

## Notes

- Values are decimals (1.0 = 100%, 1.5 = 150%).
- iPad: The plugin only works with `preferredContentMode` set to `mobile` in `capacitor.config.json` (or `capacitor.config.ts`):
  ```json
  {
    "ios": {
      "preferredContentMode": "mobile"
    }
  }
  ```

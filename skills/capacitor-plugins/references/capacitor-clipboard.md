# Clipboard

System clipboard API for copy/paste operations.

**Package:** `@capacitor/clipboard`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/clipboard

## Installation

```bash
npm install @capacitor/clipboard@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

## Usage

```typescript
import { Clipboard } from '@capacitor/clipboard';

await Clipboard.write({ string: 'Hello World' });
const { value, type } = await Clipboard.read();
```

## Notes

- `write()` accepts `string`, `image` (data URL), `url`, or `label` (Android only).
- `read()` returns the `value` and its `type`.

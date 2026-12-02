# Clipboard

System clipboard API for copy/paste operations.

**Package:** `@capacitor/clipboard`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/clipboard

## Installation

```bash
npm install @capacitor/clipboard@8
npx cap sync
```

This installs version 8, the version for Capacitor 8. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@7` for Capacitor 7 and `@6` for Capacitor 6. Without a version, npm installs version 9, which fails in a Capacitor 8 project.

## Usage

```typescript
import { Clipboard } from '@capacitor/clipboard';

await Clipboard.write({ string: 'Hello World' });
const { value, type } = await Clipboard.read();
```

## Notes

- `write()` accepts `string`, `image` (data URL), `url`, or `label` (Android only).
- `read()` returns the `value` and its `type`.

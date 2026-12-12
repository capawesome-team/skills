# Toast

Display a notification popup.

**Package:** `@capacitor/toast`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/toast

## Installation

```bash
npm install @capacitor/toast@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

## Usage

```typescript
import { Toast } from '@capacitor/toast';

await Toast.show({
  text: 'Hello!',
  duration: 'short',
  position: 'bottom',
});
```

## Notes

- `duration`: 'short' (2000ms) or 'long' (3500ms).
- `position`: 'top', 'center', 'bottom'.
- Android 12+: All toasts display at the bottom regardless of `position` setting.
- Web requires PWA Elements. Run `npm install @ionic/pwa-elements`. Then call `defineCustomElements(window)` from `@ionic/pwa-elements/loader` in the entry file of the app (for example `src/main.ts`), before the app is rendered.

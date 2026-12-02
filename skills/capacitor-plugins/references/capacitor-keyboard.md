# Keyboard

Keyboard display/visibility control and event tracking.

**Package:** `@capacitor/keyboard`

**Platforms:** Android, iOS
**Documentation:** https://capacitorjs.com/docs/apis/keyboard

## Installation

```bash
npm install @capacitor/keyboard@8
npx cap sync
```

This installs version 8, the version for Capacitor 8. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@7` for Capacitor 7 and `@6` for Capacitor 6. Without a version, npm installs version 9, which fails in a Capacitor 8 project.

## Configuration

Optional. In `capacitor.config.json` (or `capacitor.config.ts`):

```json
{
  "plugins": {
    "Keyboard": {
      "resize": "body",
      "style": "DARK",
      "resizeOnFullScreen": true,
      "autoBackdropColor": "auto"
    }
  }
}
```

- `resize`: Controls app resizing when keyboard appears (default: `native`). Values: `body`, `ionic`, `native`, `none`. iOS only.
- `style`: Override keyboard styling (`DARK`, `LIGHT`, `DEFAULT`). iOS only.
- `resizeOnFullScreen` (boolean): Android workaround for full-screen keyboard resizing. Android only.
- `autoBackdropColor` (`'off'`, `'auto'`, `'dom'`, default `'off'`, since 8.0.4): How the area behind the keyboard is colored. iOS only.

## Usage

```typescript
import { Keyboard } from '@capacitor/keyboard';

Keyboard.addListener('keyboardWillShow', (info) => {
  console.log('Keyboard height:', info.keyboardHeight);
});
Keyboard.addListener('keyboardDidHide', () => {
  console.log('Keyboard hidden');
});

await Keyboard.hide();
await Keyboard.setAccessoryBarVisible({ isVisible: false });
```

## Notes

- `show()` is Android-only.
- `setAccessoryBarVisible()` is iPhone-only.
- `setScroll()`, `setStyle()`, `setResizeMode()`, `getResizeMode()` are iOS-only.
- Events: `keyboardWillShow`, `keyboardDidShow`, `keyboardWillHide`, `keyboardDidHide`. They also work with `window.addEventListener`.

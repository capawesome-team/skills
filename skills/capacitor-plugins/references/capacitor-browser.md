# Browser

Opens an in-app browser. Uses SFSafariViewController on iOS (OAuth-compliant).

**Package:** `@capacitor/browser`

**Platforms:** Android, iOS, Web (partial)
**Documentation:** https://capacitorjs.com/docs/apis/browser

## Installation

```bash
npm install @capacitor/browser@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

## Configuration

### Android

Optional. To change the version of `androidx.browser:browser`, set `androidxBrowserVersion` in `android/variables.gradle`. In version 9 the default is `1.10.0`. In version 8 it is `1.9.0`.

## Usage

```typescript
import { Browser } from '@capacitor/browser';

await Browser.addListener('browserFinished', () => {
  console.log('Browser closed');
});

await Browser.open({ url: 'https://capacitorjs.com/', toolbarColor: '#ffffff' });

await Browser.close();
```

## Notes

- `presentationStyle` (fullscreen/popover) is iOS-only. `width` and `height` apply to `popover` on iPads.
- `windowName` is Web-only.
- The `browserFinished` and `browserPageLoaded` events are Android/iOS only. `browserPageLoaded` fires only for the URL passed to `open()`.

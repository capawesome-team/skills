# Browser

Opens an in-app browser. Uses SFSafariViewController on iOS (OAuth-compliant).

**Package:** `@capacitor/browser`

**Platforms:** Android, iOS, Web (partial)
**Documentation:** https://capacitorjs.com/docs/apis/browser

## Installation

```bash
npm install @capacitor/browser@8
npx cap sync
```

This installs version 8, the version for Capacitor 8. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@7` for Capacitor 7 and `@6` for Capacitor 6. Without a version, npm installs version 9, which fails in a Capacitor 8 project.

## Configuration

### Android

Optional. To change the version of `androidx.browser:browser`, set `androidxBrowserVersion` in `android/variables.gradle` (default: `1.9.0`).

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

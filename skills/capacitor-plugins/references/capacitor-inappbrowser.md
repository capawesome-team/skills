# InAppBrowser

Opens URLs in WebView, in-app system browser, or external browser.

**Package:** `@capacitor/inappbrowser`

**Platforms:** Android, iOS
**Documentation:** https://capacitorjs.com/docs/apis/inappbrowser

## Installation

```bash
npm install @capacitor/inappbrowser@4
npx cap sync
```

This installs version 4, the version for Capacitor 8. Read the Capacitor major of the project from `@capacitor/core` in `package.json`. Use `@2` for Capacitor 7 and `@1` for Capacitor 6. Without a version, npm installs version 5, which fails in a Capacitor 8 project.

## Configuration

### Android

Version 4 (Capacitor 8) requires a minimum Android SDK of 26. This is higher than the Capacitor 8 default. In `android/variables.gradle`:

```diff
 ext {
-    minSdkVersion = 24
+    minSdkVersion = 26
 }
```

## Usage

```typescript
import {
  DefaultSystemBrowserOptions,
  DefaultWebViewOptions,
  InAppBrowser,
} from '@capacitor/inappbrowser';

await InAppBrowser.addListener('browserClosed', () => {});
await InAppBrowser.addListener('browserPageLoaded', () => {});
await InAppBrowser.addListener('browserPageNavigationCompleted', (data) => {
  console.log(data.url);
});

await InAppBrowser.openInWebView({
  url: 'https://example.com',
  options: DefaultWebViewOptions,
});
await InAppBrowser.openInSystemBrowser({
  url: 'https://example.com',
  options: DefaultSystemBrowserOptions,
});
await InAppBrowser.openInExternalBrowser({ url: 'https://example.com' });
await InAppBrowser.close();
```

## Notes

- `url` must start with `http` or `https`.
- `openInWebView()` and `openInSystemBrowser()` take an `options` object. Start from `DefaultWebViewOptions` or `DefaultSystemBrowserOptions` and override single values.
- WebView options include `showURL`, `showToolbar`, `toolbarPosition`, `showNavigationButtons`, `clearCache`, `clearSessionCache`, `closeButtonText`, `customWebViewUserAgent`, plus the `android` and `iOS` objects.
- `close()` closes the Web View or the system browser.
- Events: `browserClosed`, `browserPageLoaded`, `browserPageNavigationCompleted`.
- The Web View has its own `localStorage` and cookies. On iOS always. On Android API 28+ since version 4.0.0. To share them with the app on Android, set `isIsolated: false` in the `android` options. This lowers the security of the app.
- An app that upgrades to version 4.0.0 or higher loses the `localStorage` and cookies that the InAppBrowser stored before, on the first run on Android.
- The system browser is Custom Tabs on Android and SFSafariViewController on iOS.

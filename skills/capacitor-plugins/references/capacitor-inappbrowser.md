# InAppBrowser

Opens URLs in WebView, in-app system browser, or external browser.

**Package:** `@capacitor/inappbrowser`

**Platforms:** Android, iOS
**Documentation:** https://capacitorjs.com/docs/apis/inappbrowser

## Installation

```bash
npm install @capacitor/inappbrowser@5
npx cap sync
```

This installs version 5, the version for Capacitor 9. The plugin has its own version numbers. Read the Capacitor major of the project from `@capacitor/core` in `package.json` and install the package of this table:

| Capacitor | Install |
| --- | --- |
| 9 | `@capacitor/inappbrowser@5` |
| 8 | `@capacitor/inappbrowser@4` |
| 7 | `@capacitor/inappbrowser@2` |
| 6 | `@capacitor/inappbrowser@1` |

## Configuration

### Android

Minimum SDK 26. In a Capacitor 9 project there is nothing to change. `minSdkVersion` in `android/variables.gradle` is 26 there already. In a project with Capacitor 8 or older, 26 is higher than the default. Raise the value in `android/variables.gradle`. The diff shows the default of Capacitor 8 as the old value:

```diff
 ext {
-    minSdkVersion = 24
+    minSdkVersion = 26
 }
```

In version 5, the plugin no longer declares the location permissions `ACCESS_COARSE_LOCATION` and `ACCESS_FINE_LOCATION`. Without them, a page in the Web View gets no location. Only if pages in the Web View need the location, add the permissions before `<application>` in `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

If the approximate location is enough, add only `ACCESS_COARSE_LOCATION`. Google Play can ask for a declaration in the Play Console for an app that declares location permissions. Tell the user. Version 4 still declares both permissions itself.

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

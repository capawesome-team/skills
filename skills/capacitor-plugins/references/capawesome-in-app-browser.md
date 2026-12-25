# In-App Browser

Open URLs in the external browser, the system browser (Custom Tabs / `SFSafariViewController`), or an embedded web view.

**Package:** `@capawesome/capacitor-in-app-browser`
**Platforms:** Android, iOS, Web (Web supports `openInExternalBrowser` only)
**Documentation:** https://capawesome.io/docs/sdks/capacitor/in-app-browser.md

## Installation

```bash
npm install @capawesome/capacitor-in-app-browser@0.3
npx cap sync
```

This installs version 0.3, the version for Capacitor 9. In a Capacitor 8 project, use `@0.2`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Android

#### Variables

Optionally define in `android/variables.gradle`:

- `$androidxBrowserVersion` version of `androidx.browser:browser` (default: `1.10.0`)

#### Permissions

Only required if web pages opened in the embedded web view should access the camera or microphone. Add to `android/app/src/main/AndroidManifest.xml` before or after the `application` tag:

```xml
<!-- Required if web pages should be able to access the camera. -->
<uses-permission android:name="android.permission.CAMERA" />
<!-- Required if web pages should be able to access the microphone. -->
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

The permissions must also be granted before a web page requests access.

### iOS

#### Privacy Descriptions

Only required if web pages opened in the embedded web view should access the camera or microphone. Add to `ios/App/App/Info.plist`:

```xml
<key>NSCameraUsageDescription</key>
<string>The camera is used by websites opened in the in-app browser.</string>
<key>NSMicrophoneUsageDescription</key>
<string>The microphone is used by websites opened in the in-app browser.</string>
```

## Usage

### Open a URL in the three browser modes

```typescript
import { InAppBrowser, IosDismissButtonStyle } from '@capawesome/capacitor-in-app-browser';

// Default browser app of the device (available on Web too).
await InAppBrowser.openInExternalBrowser({ url: 'https://capawesome.io' });

// System browser (Custom Tabs on Android, SFSafariViewController on iOS).
await InAppBrowser.openInSystemBrowser({
  url: 'https://capawesome.io',
  iosDismissButtonStyle: IosDismissButtonStyle.Close, // iOS only
  showTitle: true, // Android only
  toolbarBackgroundColor: '#008080',
});

// Embedded web view with a native toolbar.
await InAppBrowser.openInWebView({
  url: 'https://capawesome.io',
  toolbar: { backgroundColor: '#008080', textColor: '#FFFFFF', showNavigationButtons: true },
});

await InAppBrowser.close();
```

### Execute a script and exchange messages (web view only)

```typescript
import { InAppBrowser } from '@capawesome/capacitor-in-app-browser';

const { result } = await InAppBrowser.executeScript({ script: 'document.title' });

// App -> web page (page listens for the `capacitorInAppBrowserMessage` window event).
await InAppBrowser.postMessage({ data: { name: 'Capawesome' } });

// Web page -> app via window.CapacitorInAppBrowser.postMessage(...).
await InAppBrowser.addListener('browserMessageReceived', event => {
  console.log('Message received', event.data);
});
```

### Listen to navigation events and manage the cache and cookies

```typescript
import { InAppBrowser } from '@capawesome/capacitor-in-app-browser';

await InAppBrowser.addListener('browserClosed', () => console.log('closed'));
await InAppBrowser.addListener('browserPageLoaded', () => console.log('loaded'));
await InAppBrowser.addListener('browserNavigationCompleted', event => {
  console.log('Navigation completed', event.url);
});
await InAppBrowser.addListener('browserUrlChanged', event => {
  console.log('URL changed', event.url);
});

await InAppBrowser.clearCache();
await InAppBrowser.clearCookies(); // All cookies
await InAppBrowser.clearCookies({ url: 'https://capawesome.io' }); // Only the cookies of one URL
const { cookies } = await InAppBrowser.getCookies({ url: 'https://capawesome.io' });
```

### Load a page in a hidden web view and show it later

```typescript
import { InAppBrowser } from '@capawesome/capacitor-in-app-browser';

await InAppBrowser.addListener('browserPageLoaded', async () => {
  await InAppBrowser.show();
});
await InAppBrowser.openInWebView({ url: 'https://capawesome.io', preload: true });
```

## Notes

- On Web, only `openInExternalBrowser(...)` is supported. All other methods are Android/iOS only.
- `executeScript(...)`, `postMessage(...)`, `show()`, `browserNavigationCompleted`, and `browserMessageReceived` are only available for browsers opened with `openInWebView(...)`.
- All options of `openInSystemBrowser(...)` and `openInWebView(...)` are set directly on the options object. There are no `android` and `ios` option objects. An unknown option name or a lower case enum value is ignored without an error.
- `openInSystemBrowser(...)` options: `enterReaderMode` (iOS only, default `false`), `hideToolbarOnScroll` (default `false`, on iOS the toolbar collapses instead of being hidden), `iosDismissButtonStyle` (iOS only, `IosDismissButtonStyle.Cancel`, `Close` or `Done`, default `Done`), `showTitle` (Android only, default `false`), `toolbarBackgroundColor` (hex color code, no effect on iOS 26 and later).
- `openInWebView(...)` options: `acceptThirdPartyCookies` (Android only), `allowOverscroll` (iOS only, default `true`), `allowZoom` (Android only, default `false`), `androidGoBackOnBackPress` (Android only, default `true`), `dataStoreMode` (iOS only), `headers`, `iosAllowBackForwardNavigationGestures` (iOS only, default `false`), `pauseMediaInBackground` (Android only, default `true`), `preload` (default `false`), `requireUserActionForMediaPlayback` (default `false`), `toolbar`, `userAgent`.
- `toolbar` options: `backgroundColor`, `closeButtonText` (default `'Close'`), `show` (default `true`), `showNavigationButtons` (default `false`), `showUrl` (default `false`), `textColor`, `title`.
- With `preload: true`, the web view loads the URL and stays hidden until `show()` is called. The `browserPageLoaded` event is still emitted and `close()` can be called while the web view is hidden.
- On iOS, `getCookies(...)` only returns cookies from the shared data store. Cookies from a web view opened with `dataStoreMode: DataStoreMode.Isolated` are not included.
- System browser: visited URLs cannot be tracked by design. On Android, `browserPageLoaded` is not emitted for the system browser, and `browserClosed` fires when the user returns to the app.
- Embedded web view: the `dataStoreMode` option (`DataStoreMode.Isolated` | `DataStoreMode.Shared`, default `Shared`) is iOS-only. On Android the web view always uses the app-global `SHARED` store. On iOS, hiding the toolbar removes the close button, so the browser can then only be closed via `close(...)`.
- External browser: no events are emitted and `close(...)` has no effect.
- `ErrorCode` values: `BROWSER_NOT_FOUND`, `NO_BROWSER_OPEN`.

# Capacitor Platforms

Capacitor supports multiple target platforms. Each platform has its own native project and build tooling.

## Android

- **Native project**: `android/` directory, opened with Android Studio.
- **Language**: Java or Kotlin. The generated `MainActivity` is a Java file.
- **Build system**: Gradle.
- **WebView**: Android System WebView (Chromium-based), updated via Google Play. Capacitor requires WebView version 60 or higher.
- **Minimum SDK**: API 22 for Capacitor 6, API 23 for Capacitor 7, API 24 (Android 7) for Capacitor 8.
- **Tooling for Capacitor 8**: Android Studio Otter 2025.2.1 or newer, JDK 21, `compileSdkVersion` and `targetSdkVersion` 36.

Add the Android platform. The version after `@` is the major version of `@capacitor/core` in `package.json`. The example is for Capacitor 8:

```bash
npm install @capacitor/android@8
npx cap add android
```

Build and run. Without `--target` the CLI asks for a device in the terminal, so list the devices first:

```bash
npx cap run android --list
npx cap run android --target <DEVICE_ID>
```

Or open in Android Studio:

```bash
npx cap open android
```

## iOS

- **Native project**: `ios/` directory, opened with Xcode.
- **Language**: Swift.
- **Build system**: Xcode Build System.
- **Dependency manager**: Swift Package Manager (default for new projects since Capacitor 8) or CocoaPods. See `references/ios-package-managers.md`.
- **WebView**: WKWebView.
- **Minimum deployment target**: iOS 13.0 for Capacitor 6, iOS 14.0 for Capacitor 7, iOS 15.0 for Capacitor 8.
- **Xcode**: Capacitor 8 requires Xcode 26.0 or later. Xcode 27 requires the UIScene lifecycle, which Capacitor adopts in version 8.5. See `references/troubleshooting-ios.md`.

Add the iOS platform. The version after `@` is the major version of `@capacitor/core` in `package.json`. Capacitor 8 creates an SPM project by default:

```bash
npm install @capacitor/ios@8
npx cap add ios
```

To create a CocoaPods project with Capacitor 8:

```bash
npx cap add ios --packagemanager CocoaPods
```

Build and run:

```bash
npx cap run ios --list
npx cap run ios --target <DEVICE_ID>
```

Or open in Xcode:

```bash
npx cap open ios
```

## Progressive Web App (PWA)

Capacitor apps can run as PWAs in the browser without any native wrapper. The web app is served directly and uses standard Web APIs.

- No native project directory is created.
- Plugins with web implementations work automatically. Plugins without web implementations throw "not implemented" errors at runtime.
- Use `@ionic/pwa-elements` for UI fallbacks (e.g., the camera) on the web:

```bash
npm install @ionic/pwa-elements
```

Then register the elements in the app's entry file:

```typescript
import { defineCustomElements } from '@ionic/pwa-elements/loader';
defineCustomElements(window);
```

To build for PWA, configure a service worker and web manifest using the framework's PWA tooling (e.g., `@angular/pwa`, `vite-plugin-pwa`, `next-pwa`).

## Desktop (Electron & Tauri)

Capacitor apps can target desktop platforms (macOS, Windows, Linux) via the Capawesome platforms [`@capawesome/capacitor-electron`](https://capawesome.io/docs/sdks/capacitor/electron/) and [`@capawesome/capacitor-tauri`](https://capawesome.io/docs/sdks/capacitor/tauri/).

- **Electron**: maximum plugin compatibility (Node-based plugin implementations plus automatic web fallback) and web-bundle update support through Capawesome Cloud Live Updates, with larger binaries (bundled Chromium). Supports Capacitor 6+ and Electron 28+. Native project: `electron/`.
- **Tauri**: tiny system-webview binaries and a deny-by-default Rust core, with a scoped plugin story (built-in `@capacitor/app`, curated shims, web fallback). Requires Capacitor 8+ and the Rust toolchain. Native project: `src-tauri/`.

Add a desktop platform:

```bash
npm install @capawesome/capacitor-electron
npx cap add @capawesome/capacitor-electron
cd electron && npm install && cd ..
# or
npm install @capawesome/capacitor-tauri
npx cap add @capawesome/capacitor-tauri
```

Always use the full package name with Capacitor CLI commands. A bare `npx cap sync` only processes Android, iOS and web, and `npx cap sync electron` silently does nothing. Native plugins from iOS/Android are **not** available on desktop — evaluate plugin availability before committing to a desktop target. For platform selection, setup, packaging, and plugin compatibility details, use the `capacitor-platforms` skill.

## Platform Detection at Runtime

Use `Capacitor.getPlatform()` to detect the current platform at runtime:

```typescript
import { Capacitor } from '@capacitor/core';

const platform = Capacitor.getPlatform();
// Returns 'android', 'ios' or 'web'.
// With the desktop platforms it returns 'electron' or 'tauri'.

if (Capacitor.isNativePlatform()) {
  // Running on Android or iOS, or on the Electron or Tauri platform
}
```

Use platform detection to conditionally execute platform-specific code or to provide fallback behavior on the web.

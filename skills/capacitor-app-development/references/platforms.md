# Capacitor Platforms

Capacitor supports multiple target platforms. Each platform has its own native project and build tooling.

## Android

- **Native project**: `android/` directory, opened with Android Studio.
- **Language**: Java or Kotlin. The generated `MainActivity` is a Java file.
- **Build system**: Gradle.
- **WebView**: Android System WebView (Chromium-based), updated via Google Play. Capacitor requires WebView version 60 or higher.
- **Versions**: The SDK levels and the tools depend on the major version of `@capacitor/core` in `package.json`:

  | Capacitor | `minSdkVersion` | `compileSdkVersion` and `targetSdkVersion` | Android Studio | JDK |
  | --------- | --------------- | ------------------------------------------ | -------------- | --- |
  | 6 | 22 | 34 | Hedgehog 2023.1.1+ | 17 |
  | 7 | 23 | 35 | Ladybug 2024.2.1+ | 21 |
  | 8 | 24 (Android 7) | 36 | Otter 2025.2.1+ | 21 |
  | 9 | 26 (Android 8) | 37 | 2026.1.4+ | The JDK that Android Studio ships |

- **Capacitor 9**: `MainActivity` enables edge-to-edge (see `references/edge-to-edge.md`). Release builds run R8 by default (see `references/troubleshooting-android.md`). The app targets Android 17, where a connection to a device on the local network needs the permission `ACCESS_LOCAL_NETWORK` (see `references/troubleshooting-android.md`).

Add the Android platform:

```bash
npm install @capacitor/android@9
npx cap add android
```

This installs version 9, the version for Capacitor 9. The major version must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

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
- **Versions**: The deployment target and the Xcode version depend on the major version of `@capacitor/core` in `package.json`:

  | Capacitor | Minimum deployment target | Xcode |
  | --------- | ------------------------- | ----- |
  | 6 | iOS 13.0 | 15.0+ |
  | 7 | iOS 14.0 | 16.0+ |
  | 8 | iOS 15.0 | 26.0+ |
  | 9 | iOS 16.0 | 27.0+ |

- **Entry point**: A Capacitor 9 app starts from the SwiftUI `App` struct in `ios/App/App/App.swift`. Up to Capacitor 8 the app starts from `ios/App/App/AppDelegate.swift`. Xcode 27 requires the UIScene lifecycle, which Capacitor adopts in version 8.5 with `ios/App/App/SceneDelegate.swift`. See `references/troubleshooting-ios.md`.

Add the iOS platform. Capacitor 8 and 9 create an SPM project by default:

```bash
npm install @capacitor/ios@9
npx cap add ios
```

This installs version 9, the version for Capacitor 9. The major version must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

To create a CocoaPods project with Capacitor 8 or 9:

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

Capacitor apps can target desktop platforms (macOS, Windows, Linux) via the Capawesome platforms [`@capawesome/capacitor-electron`](https://capawesome.io/docs/sdks/capacitor/electron.md) and [`@capawesome/capacitor-tauri`](https://capawesome.io/docs/sdks/capacitor/tauri.md).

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

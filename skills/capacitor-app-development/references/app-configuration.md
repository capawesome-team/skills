# App Configuration

Capacitor is configured through `capacitor.config.ts` (TypeScript) or `capacitor.config.json` (JSON) in the project root. Full schema: https://capacitorjs.com/docs/config

After every change to the configuration file, run `npx cap sync` so the native projects receive it.

## Configuration File Formats

### TypeScript (recommended)

```typescript
import type { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  appId: 'com.example.myapp',
  appName: 'My App',
  webDir: 'dist',
};

export default config;
```

### JSON

```json
{
  "appId": "com.example.myapp",
  "appName": "My App",
  "webDir": "dist"
}
```

TypeScript is preferred because it enables IDE autocompletion and type checking for all configuration options.

## Core Properties

| Property | Type | Description |
| -------- | ---- | ----------- |
| `appId` | `string` | App identifier in reverse-domain format (e.g., `com.example.myapp`). Known as the Bundle ID on iOS and the Application ID on Android. |
| `appName` | `string` | Display name of the app. |
| `webDir` | `string` | Directory containing the built web assets (e.g., `dist`, `www`, `build`). It must contain the final `index.html`. |
| `loggingBehavior` | `'none' \| 'debug' \| 'production'` | When Capacitor writes to the native log. `debug` (default) logs in debug builds only, `production` always logs, `none` never logs. |
| `backgroundColor` | `string` | Background color of the WebView. |
| `zoomEnabled` | `boolean` | Enable zooming within the WebView. Default `false`. Since Capacitor 6. |
| `initialFocus` | `boolean` | Whether to give the WebView initial focus. Default `true`. Since Capacitor 7. |
| `overrideUserAgent` | `string` | User agent of the WebView. |
| `appendUserAgent` | `string` | String to append to the original user agent. Ignored if `overrideUserAgent` is used. |
| `includePlugins` | `string[]` | Allowlist of plugin package names for `npx cap sync`. If unset, Capacitor reads the plugins from `package.json`. |

`backgroundColor`, `zoomEnabled`, `initialFocus`, `loggingBehavior`, `overrideUserAgent`, `appendUserAgent` and `includePlugins` can also be set under `android` or `ios`. The platform value overrides the global one.

`bundledWebRuntime` was removed in Capacitor 7. Delete it from the configuration if it is still set to `false`.

## Server Configuration

Control how the WebView loads content:

```typescript
const config: CapacitorConfig = {
  server: {
    url: 'http://192.168.1.68:8100',    // Load from a remote URL (for live reload)
    cleartext: true,                      // Allow HTTP (non-HTTPS) traffic
    androidScheme: 'https',               // URL scheme for Android (default: 'https')
    iosScheme: 'capacitor',               // URL scheme for iOS (default: 'capacitor')
    hostname: 'localhost',                 // Hostname for the local server (default: 'localhost')
    allowNavigation: ['example.com'],      // Additional hosts the WebView can navigate to
    errorPath: 'error.html',              // Local HTML page to display in case of errors
    appStartPath: '/start',               // Path to append to the app URL (since Capacitor 7.3.0)
  },
};
```

- **`url`**: Load an external URL in the WebView. Intended for live reload during development. **Not intended for production. Do not commit to version control.**
- **`cleartext`**: Set to `true` to allow HTTP traffic. On Android, cleartext traffic is disabled by default as of API 28. Not intended for production.
- **`androidScheme`**: The local scheme on Android. Default is `https`. Changing this is like shipping the app on a different domain: data in cookies and `localStorage` is no longer accessible. Only `http` and `https` are safe values.
- **`iosScheme`**: The local scheme on iOS. Default is `capacitor`. It cannot be set to a scheme that WKWebView already handles, such as `http` or `https`.
- **`hostname`**: Keep `localhost`. It allows Web APIs that require a secure context.
- **`allowNavigation`**: By default, all external URLs are opened in the external browser. This list adds URLs the WebView itself can navigate to. Not intended for production.

## Plugin Configuration

Configure plugin-specific options under the `plugins` key, by plugin class name:

```typescript
const config: CapacitorConfig = {
  plugins: {
    SplashScreen: {
      launchShowDuration: 2000,
      backgroundColor: '#ffffff',
    },
    Keyboard: {
      resize: 'body',
      resizeOnFullScreen: true,
    },
    SystemBars: {
      insetsHandling: 'css',
      style: 'DARK',
    },
  },
};
```

Each plugin documents its own configuration options. Refer to the plugin's documentation for available keys.

Options of the plugins that ship with `@capacitor/core`:

| Plugin | Option | Description |
| ------ | ------ | ----------- |
| `SystemBars` | `insetsHandling` | `'native'`, `'css'` (default in Capacitor 8) or `'disable'`. Android only. See `references/edge-to-edge.md`. |
| `SystemBars` | `initialViewportFitValueHint` | `'auto'`, `'contain'` or `'cover'`. A hint for the initial `viewport-fit` value to prevent layout jumps. Android only. |
| `SystemBars` | `style` | `'DARK'`, `'LIGHT'` or `'DEFAULT'`. The style of the text and icons of the system bars. |
| `SystemBars` | `hidden` | Hide the system bars on start. Default `false`. |
| `SystemBars` | `animation` | `'FADE'` (default) or `'NONE'`. iOS only. |
| `CapacitorHttp` | `enabled` | Let `CapacitorHttp` override the global `fetch` and `XMLHttpRequest` on native. Default `false`. |
| `CapacitorCookies` | `enabled` | Let `CapacitorCookies` override the global `document.cookie` on native. Default `false`. |

## Android-Specific Configuration

```typescript
const config: CapacitorConfig = {
  android: {
    path: 'android',                      // Path to the Android project (default: 'android')
    buildOptions: {
      releaseType: 'AAB',                 // 'AAB' (default) or 'APK'
      signingType: 'apksigner',           // 'jarsigner' (default) or 'apksigner'
      keystorePath: process.env.KEYSTORE_PATH,
      keystorePassword: process.env.KEYSTORE_PASSWORD,
      keystoreAlias: process.env.KEYSTORE_ALIAS,
      keystoreAliasPassword: process.env.KEYSTORE_ALIAS_PASSWORD,
    },
    flavor: 'production',                 // Flavor to use with `npx cap run`
    allowMixedContent: false,             // Allow mixed content in the WebView. Not for production.
    captureInput: false,                  // Use a simpler keyboard with some limitations
    minWebViewVersion: 60,                // Minimum supported WebView version (default: 60, not lower than 55)
    useLegacyBridge: false,               // Use the legacy `addJavascriptInterface` bridge
    resolveServiceWorkerRequests: true,   // Route service worker requests through the Capacitor bridge
    webContentsDebuggingEnabled: false,   // Always enable debuggable web content
  },
};
```

Never write a keystore password as plain text into the configuration file. The file is committed to version control. Read the values from environment variables as shown. This needs the TypeScript format.

## iOS-Specific Configuration

```typescript
const config: CapacitorConfig = {
  ios: {
    path: 'ios',                          // Path to the iOS project (default: 'ios')
    scheme: 'App',                        // Xcode scheme (default: 'App')
    contentInset: 'never',                // 'automatic', 'scrollableAxes', 'never' (default), 'always'
    scrollEnabled: true,                  // Whether the scroll view is scrollable
    allowsLinkPreview: false,             // Allow destination previews when pressing on links
    limitsNavigationsToAppBoundDomains: false,
    preferredContentMode: 'recommended',  // 'recommended' (default), 'mobile' or 'desktop'
    handleApplicationNotifications: true, // Let Capacitor handle local and push notifications
    webContentsDebuggingEnabled: false,   // Enable debuggable web content for release builds
    buildOptions: {
      signingStyle: 'automatic',          // 'automatic' (default) or 'manual'
      exportMethod: 'app-store-connect',  // Export method for xcodebuild
      signingCertificate: 'Apple Distribution',
      provisioningProfile: 'My Profile',
    },
  },
};
```

## WebView Debugging

`webContentsDebuggingEnabled` is `false` by default on both platforms, and web content is debuggable in development builds without it. Setting it to `true` makes the web content of **release** builds debuggable as well. Leave it out or set it to `false` for production. See `references/security.md`.

## Swift Package Manager Options

For iOS projects that use Swift Package Manager, Capacitor 8 has experimental options under `experimental.ios.spm`:

```typescript
const config: CapacitorConfig = {
  experimental: {
    ios: {
      spm: {
        swiftToolsVersion: '5.9',
        packageTraits: {
          '@capacitor-firebase/analytics': ['.defaults'],
        },
        packageOptions: {
          '@capacitor-firebase/messaging': { symlink: true },
        },
      },
    },
  },
};
```

- **`swiftToolsVersion`** (since 8.3.0): The Swift tools version in the `Package.swift` header. Default `'5.9'`. Capacitor does not officially support Swift 6 yet.
- **`packageTraits`** (since 8.3.0): Package traits per plugin ID. It requires `swiftToolsVersion` `'6.1'` or higher. Include `.defaults` to keep the default traits of a package.
- **`packageOptions`** (since 8.4.0): Options per plugin ID. `symlink: true` creates a symlink to the plugin folder, which helps when plugin names conflict. `moduleAliases` avoids target name conflicts in dependencies.

Only add these options when a plugin's documentation asks for them.

## Environment-Specific Configuration

Use the TypeScript config format to conditionally apply settings based on environment variables:

```typescript
import type { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  appId: 'com.example.myapp',
  appName: 'My App',
  webDir: 'dist',
};

if (process.env.NODE_ENV === 'development') {
  config.server = {
    url: 'http://192.168.1.68:8100',
    cleartext: true,
  };
}

export default config;
```

This avoids accidentally shipping development settings in production builds.

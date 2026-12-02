# Security Best Practices

Security guidelines for Capacitor app development.

## Never Embed Secrets in App Code

Client-side code (JavaScript, HTML, CSS) bundled in the app can be extracted through basic analysis. Never embed:

- API keys with write or admin access
- Encryption keys
- Database credentials
- OAuth client secrets
- Service account keys

**Instead**: Move operations requiring secret keys to a server-side API or serverless function. The app should call the server API, and the server handles the secret.

Watch for environment variable plugins of the build tool. They can inject sensitive values into the app code at build time.

Read-only API keys (e.g., Google Maps API key restricted by platform) are acceptable in client code but should still be restricted by platform and usage quotas.

The same holds for the Capacitor configuration file. `capacitor.config.ts` is committed and copied into the app. Never write a keystore password, a token or a license key into it as plain text. Read such values from environment variables (see `references/app-configuration.md`).

## Secure Storage for Sensitive Client Data

Do not store authentication tokens, encryption keys, or credentials in `localStorage`, `IndexedDB`, or `@capacitor/preferences`. These are not encrypted.

**Use native secure storage**:

- **iOS**: Keychain Services.
- **Android**: Android Keystore.

Plugins that wrap these APIs:

- `@capawesome-team/capacitor-secure-preferences` — Encrypted key-value storage. It is a Premium SDK and needs a [Capawesome Cloud](https://capawesome.io/pricing/) plan.

For plugin installation and configuration, use the `capacitor-plugins` skill.

## HTTPS Only

Never make requests to unencrypted HTTP endpoints. All network requests should use `https://`.

In `capacitor.config.ts`, do not set `server.cleartext: true`, `server.url` or `android.allowMixedContent: true` in production builds. These settings are intended for development (e.g., live reload).

## Content Security Policy (CSP)

Add a Content Security Policy meta tag to the `<head>` of `index.html` to restrict which resources the WebView can load:

```html
<meta http-equiv="Content-Security-Policy"
      content="default-src 'self';
               script-src 'self';
               style-src 'self' 'unsafe-inline';
               img-src 'self' data: https:;
               connect-src 'self' https://api.example.com;">
```

Adjust the policy based on the app's requirements:

- `default-src 'self'` — Only allow resources from the app's origin by default.
- `script-src 'self'` — Only allow scripts from the app's origin.
- `connect-src` — Whitelist API endpoints the app communicates with.
- `img-src` — Allow image sources as needed.

Test the policy on a device. A policy that is too strict blocks the app's own requests, and the errors only show up in the WebView console.

## Deep Link Security

- Prefer **Universal Links** (iOS) and **App Links** (Android) over custom URL schemes. Universal Links and App Links are verified via HTTPS domain ownership and cannot be hijacked by other apps.
- Never send sensitive data (tokens, credentials) through URL scheme parameters.
- For OAuth2 flows, use **PKCE (Proof Key for Code Exchange)** to prevent token interception during the callback.

See `references/deep-links.md` for deep link setup.

## WebView Debugging

`webContentsDebuggingEnabled` is `false` by default. Web content is debuggable in development builds without it. Setting it to `true` also makes the web content of **release** builds debuggable. Leave the option out or set it to `false`:

```typescript
const config: CapacitorConfig = {
  android: {
    webContentsDebuggingEnabled: false,
  },
  ios: {
    webContentsDebuggingEnabled: false,
  },
};
```

When web content debugging is on, anyone with physical access to the device can inspect the WebView's content, network requests, and local storage using Chrome DevTools (Android) or Safari Web Inspector (iOS).

Also keep `loggingBehavior` at its default of `debug`. With `production`, Capacitor writes log statements in release builds, which can leak information on the device.

## Code Obfuscation

The web layer is inherently inspectable. To make reverse engineering harder:

- Minify and bundle JavaScript for production (standard build tooling handles this).
- Do not ship source map files inside the app.
- Avoid including proprietary algorithms or business logic in the client code. Move sensitive logic to the server.
- Consider using JavaScript obfuscation tools for additional protection, though obfuscation is not a substitute for proper server-side security.

For the native Android code, see the `capacitor-android-dex-optimization` skill.

## Network Certificate Pinning

For apps that communicate with a specific API backend, consider certificate pinning to prevent man-in-the-middle attacks. Certificate pinning ensures the app only trusts a specific server certificate rather than any certificate signed by a trusted CA.

This requires native implementation on each platform and must be updated when server certificates rotate.

## Privacy Manifest (iOS)

Apple requires approved reasons for the use of certain APIs. Since May 1, 2024, a new or updated app must include them when it is submitted to App Store Connect. Plugins such as `@capacitor/filesystem` and `@capacitor/preferences` use such APIs.

The reasons are declared in a privacy manifest file, `ios/App/App/PrivacyInfo.xcprivacy`. A new Capacitor project does **not** contain this file. Check for it:

```bash
ls ios/App/App/PrivacyInfo.xcprivacy
```

If it is missing and the app needs one, create `ios/App/App/PrivacyInfo.xcprivacy`. This sample declares the UserDefaults API that `@capacitor/preferences` uses:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>NSPrivacyTracking</key>
    <false/>
    <key>NSPrivacyAccessedAPITypes</key>
    <array>
      <dict>
        <key>NSPrivacyAccessedAPIType</key>
        <string>NSPrivacyAccessedAPICategoryUserDefaults</string>
        <key>NSPrivacyAccessedAPITypeReasons</key>
        <array>
          <string>CA92.1</string>
        </array>
      </dict>
    </array>
    <key>NSPrivacyTrackingDomains</key>
    <array/>
  </dict>
</plist>
```

Rules:

- The file must be part of the App target in Xcode. A file that only exists on disk is not bundled. Ask the user to add it in Xcode (File > New File > App Privacy File, with the app checked in the Targets list), or to add the existing file to the App target.
- Each plugin documents the API types and reason codes it needs. Read the "Privacy Manifest" section of the plugin's documentation and add one `<dict>` per API type to `NSPrivacyAccessedAPITypes`.
- Never invent a reason code. The codes are defined in [Apple's documentation](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api).

Guide: https://capacitorjs.com/docs/ios/privacy-manifest

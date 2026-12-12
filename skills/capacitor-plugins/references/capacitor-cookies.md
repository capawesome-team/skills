# Cookies

Native cookie management by patching `document.cookie` to use native libraries.

**Package:** `@capacitor/core` (bundled)

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/cookies

## Installation

Bundled with `@capacitor/core`. No separate install needed.

## Configuration

The patching of `document.cookie` is disabled by default. Enable it in `capacitor.config.json` (or `capacitor.config.ts`):

```json
{
  "plugins": {
    "CapacitorCookies": {
      "enabled": true
    }
  }
}
```

- `enabled` (boolean, default `false`): Patch `document.cookie` to use native libraries.
- `disabled` (boolean, default `false`): Only with Capacitor 9.1.0 or newer. `true` stops the plugin from loading on iOS and Android. Its methods then fail as unimplemented, and `document.cookie` is not patched, even with `enabled: true`. On Android, native requests such as those of `CapacitorHttp` then no longer share the cookies of the web view.

### iOS

As of iOS 14, third-party cookies do not work by default. To get better support, list the domains in `ios/App/App/Info.plist` (up to 10 domains):

```xml
<key>WKAppBoundDomains</key>
<array>
  <string>www.mydomain.com</string>
  <string>api.mydomain.com</string>
</array>
```

## Usage

```typescript
import { CapacitorCookies } from '@capacitor/core';

await CapacitorCookies.setCookie({
  url: 'https://example.com',
  key: 'token',
  value: 'abc123',
});
const cookies = await CapacitorCookies.getCookies({ url: 'https://example.com' });
await CapacitorCookies.deleteCookie({ url: 'https://example.com', key: 'token' });
await CapacitorCookies.clearCookies({ url: 'https://example.com' });
await CapacitorCookies.clearAllCookies();
```

## Notes

- With `enabled: true`, reads and writes of `document.cookie` go through the native cookie store.
- `setCookie()` also takes the optional `path` and `expires`.
- `clearCookies()` clears the cookies of one URL. `clearAllCookies()` clears all cookies on the device.

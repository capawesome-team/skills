# OAuth

Capacitor plugin for communicating with OAuth 2.0 and OpenID Connect providers. Implements Authorization Code flow with PKCE.

**Package:** `@capawesome-team/capacitor-oauth`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/oauth/
**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-oauth
npx cap sync
```

## Configuration

### Android

#### Redirect Scheme

Add to `android/app/build.gradle` inside the `android > defaultConfig` block:

```groovy
android {
    defaultConfig {
        manifestPlaceholders = [appAuthRedirectScheme: "com.example.app"]
    }
}
```

Replace `com.example.app` with the scheme of your redirect URI.

#### App Links (optional)

Only for an `https` redirect URI such as `https://example.com/oauth/callback`. Add this activity inside the `application` tag in `android/app/src/main/AndroidManifest.xml`. Replace `example.com` and `/oauth/callback` with the host and path of the redirect URI:

```xml
<activity
    android:name="net.openid.appauth.RedirectUriReceiverActivity"
    android:exported="true">
    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data
            android:scheme="https"
            android:host="example.com"
            android:path="/oauth/callback" />
    </intent-filter>
</activity>
```

The manifest merger adds the intent filter to the activity that AppAuth declares. Android verifies the link against the `assetlinks.json` file hosted on the domain. The same URL must not also be claimed by `MainActivity`. Keep the `appAuthRedirectScheme` placeholder from the Redirect Scheme section. It still registers the custom scheme fallback.

#### Variables

Defined in `android/variables.gradle`:

- `$appAuthVersion` version of `net.openid:appauth` (default: `0.11.1`)

#### Proguard

If using Proguard, add to `android/app/proguard-rules.pro`:

```
-keep class io.capawesome.capacitorjs.plugins.** { *; }
```

### iOS

A custom scheme redirect URI such as `com.example.app://oauth/callback` needs no configuration.

#### Universal Links (optional)

Only for an `https` redirect URI such as `https://example.com/oauth/callback`:

1. Add the **Associated Domains** capability with the entry `applinks:example.com`. Its entitlement is the key `com.apple.developer.associated-domains` with an array that holds the string `applinks:example.com`. Add it by the rule in [ios-entitlements.md](ios-entitlements.md).
2. Host an `apple-app-site-association` file on the domain that lists the path of the redirect URI. See https://developer.apple.com/documentation/xcode/supporting-associated-domains.
3. Call `login(...)` with `browserMode: BrowserMode.External`. The in-app browser cannot receive universal links.

The plugin picks the callback up itself. No app code is needed.

## Usage

### Login

```typescript
import { Oauth } from '@capawesome-team/capacitor-oauth';

const result = await Oauth.login({
  issuerUrl: 'https://accounts.google.com',
  clientId: 'YOUR_CLIENT_ID',
  redirectUrl: 'com.example.app://oauth/callback',
  scopes: ['openid', 'profile', 'email', 'offline_access'],
});
console.log('Access token:', result.accessToken);
console.log('ID token:', result.idToken);
console.log('Refresh token:', result.refreshToken);
```

### Login in the external browser (iOS)

```typescript
import { BrowserMode, Oauth } from '@capawesome-team/capacitor-oauth';

const result = await Oauth.login({
  issuerUrl: 'https://auth.example.com',
  clientId: 'YOUR_CLIENT_ID',
  redirectUrl: 'https://example.com/oauth/callback',
  // Custom scheme that a fallback page may redirect to.
  additionalRedirectUrls: ['com.example.app://oauth/callback'],
  browserMode: BrowserMode.External,
  scopes: ['openid', 'profile', 'email', 'offline_access'],
});
```

### Refresh token

```typescript
import { Oauth } from '@capawesome-team/capacitor-oauth';

const result = await Oauth.refreshToken({
  issuerUrl: 'https://accounts.google.com',
  clientId: 'YOUR_CLIENT_ID',
  refreshToken: 'YOUR_REFRESH_TOKEN',
});
console.log('New access token:', result.accessToken);
```

### Logout

```typescript
import { Oauth } from '@capawesome-team/capacitor-oauth';

await Oauth.logout({
  issuerUrl: 'https://accounts.google.com',
  idToken: 'YOUR_ID_TOKEN',
  postLogoutRedirectUrl: 'com.example.app://oauth/logout',
});
```

### Handle web redirect callback

```typescript
import { Oauth } from '@capawesome-team/capacitor-oauth';
import { Capacitor } from '@capacitor/core';

if (Capacitor.getPlatform() === 'web') {
  const result = await Oauth.handleRedirectCallback();
  console.log('Access token:', result.accessToken);
}
```

### Decode an ID token

```typescript
import { Oauth } from '@capawesome-team/capacitor-oauth';

const { payload } = await Oauth.decodeIdToken({ token: 'YOUR_ID_TOKEN' });
console.log('Claims:', payload);
```

## Notes

- Works with any OAuth 2.0 / OpenID Connect provider (Auth0, Azure AD, Amazon Cognito, Okta, OneLogin, etc.).
- Supports auto-discovery via `issuerUrl` (fetches `.well-known/openid-configuration`). Alternatively, provide `authorizationEndpoint` and `tokenEndpoint` directly.
- `handleRedirectCallback()` is only available on Web. Call it on page load when the URL contains authorization response parameters.
- On iOS the redirect URI that the provider returns must match `redirectUrl` exactly, including a trailing slash. If it does not, `login(...)` never resolves.
- `browserMode` (`BrowserMode.InApp` by default, `BrowserMode.External`) and `additionalRedirectUrls` are iOS only, since 0.1.13. Android always uses a Custom Tab. `additionalRedirectUrls` only works with `BrowserMode.External`. `prefersEphemeralWebBrowserSession` (iOS only) cannot be combined with `BrowserMode.External`.
- With `BrowserMode.External` the system cannot tell the app when the user leaves the browser. The pending call stays pending until the next `login(...)` or `logout(...)` call rejects it with `USER_CANCELED`.
- On Android the in-app browser closes when the user reopens the app from the launcher icon. The plugin opens it again by itself. To keep it alive, see the Troubleshooting section of the documentation.
- Token helpers: `isAccessTokenAvailable()`, `isAccessTokenExpired()`, `isRefreshTokenAvailable()`, `getAccessTokenExpirationDate()` (ISO 8601 string).
- Some providers (e.g. Microsoft Entra ID) may not redirect back after logout, resulting in a `USER_CANCELED` error even though logout succeeded.
- `decodeIdToken()` decodes the JWT without verification. Use server-side validation for production.
- Compatible with `@capawesome-team/capacitor-secure-preferences` for secure token storage.

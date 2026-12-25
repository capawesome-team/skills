# Auth Connect → Capawesome OAuth

Migrate from `@ionic-enterprise/auth` to `@capawesome-team/capacitor-oauth`.

The public guide is [Alternative to the Ionic Auth Connect Plugin](https://capawesome.io/blog/alternative-to-ionic-auth-connect-plugin/). The API reference is the [OAuth plugin documentation](https://capawesome.io/docs/sdks/capacitor/oauth.md).

## Feature Mapping

| Feature                             | Auth Connect               | Capawesome OAuth                          |
| ----------------------------------- | -------------------------- | ----------------------------------------- |
| OAuth 2.0 Authorization Code + PKCE | Yes                        | Yes                                       |
| OpenID Connect support              | Yes                        | Yes                                       |
| Automatic endpoint discovery        | Yes                        | Yes                                       |
| Token refresh                       | Yes                        | Yes                                       |
| ID token decoding                   | Yes                        | Yes                                       |
| Access token expiration check       | Yes                        | Yes                                       |
| Logout via the end-session endpoint | Yes                        | Yes                                       |
| Multi-provider support              | Yes                        | Yes                                       |
| Android, iOS, Web                   | Yes                        | Yes                                       |
| Secure token storage                | Separate plugin            | Works with `@capawesome-team/capacitor-secure-preferences` |

### Method Mapping

| Auth Connect (`AuthConnect`) | Capawesome OAuth (`Oauth`) |
| ---------------------------- | -------------------------- |
| `setup(config)` | Not needed. Remove the call |
| `login(provider, options)` | `login({ issuerUrl, clientId, redirectUrl, scopes, additionalParameters })` |
| `handleLoginCallback(url)` | `handleRedirectCallback()` (Web only) |
| `refreshSession(provider, authResult)` | `refreshToken({ issuerUrl, clientId, refreshToken })` |
| `isAccessTokenExpired(authResult)` | `isAccessTokenExpired({ accessTokenExpirationDate })` → `{ isExpired }` |
| `isAccessTokenAvailable(authResult)` | `isAccessTokenAvailable({ accessToken })` → `{ isAvailable }` |
| `isRefreshTokenAvailable(authResult)` | `isRefreshTokenAvailable({ refreshToken })` → `{ isAvailable }` |
| `decodeToken('id', authResult)` | `decodeIdToken({ token })` → `{ header, payload }` |
| `logout(provider, authResult)` | `logout({ issuerUrl, idToken, postLogoutRedirectUrl })` |

## Key Differences

- **No setup step**: Auth Connect requires `AuthConnect.setup(...)` before use. The Capawesome OAuth plugin needs no upfront configuration — pass options directly to each method call.
- **No provider classes**: Auth Connect uses provider-specific classes (e.g., `Auth0Provider`). The Capawesome plugin uses a single, universal API for all providers.
- **Issuer URL instead of discovery URL**: Auth Connect requires the full discovery URL. The Capawesome plugin only needs the issuer URL. It reads the discovery document from `{issuerUrl}/.well-known/openid-configuration` by itself. To get the issuer URL, remove `/.well-known/openid-configuration` from the old discovery URL. A provider without discovery works with `authorizationEndpoint` and `tokenEndpoint` in place of `issuerUrl`.
- **Scopes as array**: Auth Connect takes a space-delimited string, while the Capawesome plugin takes an array of strings.
- **Individual token parameters**: Auth Connect operates on a combined `AuthResult` object. The Capawesome plugin takes individual values (e.g., `refreshToken`, `accessToken`).
- **Result object**: `Oauth.login()`, `Oauth.refreshToken()`, and `Oauth.handleRedirectCallback()` return `{ accessToken, accessTokenExpirationDate, idToken, refreshToken, scope, tokenType }`. `accessTokenExpirationDate` is in epoch milliseconds. `scope` is a space-delimited string.
- **Token storage is up to the app**: The plugin returns the tokens and does not store them. Keep the storage the app already uses. If the app has none, store the result with `@capawesome-team/capacitor-secure-preferences`. That plugin is a Premium SDK of its own and must be selected too (Step 2 of `SKILL.md`).
- **Capacitor version**: Version 0.2 of the plugin is for Capacitor 9. Version 0.1 is for Capacitor 8.
- **Swift Package Manager only on iOS**: Version 0.2 of the plugin does not support CocoaPods. If `ios/App/Podfile` exists, the iOS project must move to Swift Package Manager first with the `capacitor-app-spm-migration` skill.
- **Logout needs a redirect URL**: With version 0.2 of the plugin, `Oauth.logout()` requires `postLogoutRedirectUrl` on all platforms. A call without it rejects. See step 8.

## Step-by-Step Migration

### 1. Remove Auth Connect and install the Capawesome OAuth plugin

```bash
npm uninstall @ionic-enterprise/auth
```

Install the Capawesome OAuth plugin using the `capacitor-plugins` skill or follow the installation instructions in the reference file `references/capawesome-oauth.md` in the `capacitor-plugins` skill.

One platform setting is needed for a redirect URL with a custom scheme on Android. In `android/app/build.gradle`, set the scheme of the redirect URL as the `appAuthRedirectScheme` placeholder. For the redirect URL `com.example.app://callback`, the scheme is `com.example.app`:

```diff
 android {
     defaultConfig {
+        manifestPlaceholders = [appAuthRedirectScheme: "com.example.app"]
     }
 }
```

If `defaultConfig` already has a `manifestPlaceholders` line, add the entry to it and do not add a second line.

### 2. Remove the setup call

Delete the `AuthConnect.setup(...)` call. The Capawesome OAuth plugin needs no setup.

```diff
-import { AuthConnect } from '@ionic-enterprise/auth';
-
-await AuthConnect.setup({
-  platform: 'capacitor',
-  logLevel: 'DEBUG',
-  ios: { webView: 'private' },
-  web: { uiMode: 'popup', authFlow: 'PKCE' },
-});
```

Options of the setup call have no direct counterpart. The login options of the Capawesome plugin that control the browser on iOS are `prefersEphemeralWebBrowserSession` (a session that shares no cookies with the browser of the user) and `browserMode`. Read the [`LoginOptions`](https://capawesome.io/docs/sdks/capacitor/oauth.md#loginoptions) before setting one of them.

### 3. Replace login

**Before:**

```typescript
import { AuthConnect, Auth0Provider } from '@ionic-enterprise/auth';

const provider = new Auth0Provider();
const result = await AuthConnect.login(provider, {
  audience: 'https://api.example.com',
  clientId: 'YOUR_CLIENT_ID',
  discoveryUrl: 'https://example.auth0.com/.well-known/openid-configuration',
  redirectUri: 'com.example.app://callback',
  scope: 'openid profile email offline_access',
  logoutUrl: 'com.example.app://logout',
});
```

**After:**

```typescript
import { Oauth } from '@capawesome-team/capacitor-oauth';

const result = await Oauth.login({
  issuerUrl: 'https://example.auth0.com',
  clientId: 'YOUR_CLIENT_ID',
  redirectUrl: 'com.example.app://callback',
  scopes: ['openid', 'profile', 'email', 'offline_access'],
  additionalParameters: { audience: 'https://api.example.com' },
});
```

Rules for the values:

- **Keep the redirect URL of the old code** (`redirectUri` → `redirectUrl`). It is registered with the identity provider. A new value fails until the user registers it there.
- On iOS, the redirect URL that the provider returns must match `redirectUrl` exactly, including a trailing slash. Otherwise `login()` never resolves with `BrowserMode.External`. In the in-app browser, version 0.2 of the plugin rejects the call with the message `URL does not match the expected redirect URI.`
- On iOS with version 0.2 of the plugin, an `https` `redirectUrl` or `postLogoutRedirectUrl` in the in-app browser needs the `webcredentials` associated domain for its host and iOS 17.4 or later. Without the associated domain, and always on iOS below 17.4, `login()` and `logout()` reject at once with `USER_CANCELED`. A rejected `logout()` does not end the session at the provider. If the old code uses an `https` redirect URL, pass `browserMode: BrowserMode.External`. Import `BrowserMode` from `@capawesome-team/capacitor-oauth`.
- `audience` and other provider-specific values go into `additionalParameters`.
- `logoutUrl` is not a login option. Pass it as `postLogoutRedirectUrl` to `Oauth.logout()` (step 8).

### 4. Replace redirect callback handling (Web only)

**Before:**

```typescript
import { AuthConnect } from '@ionic-enterprise/auth';

const result = await AuthConnect.handleLoginCallback(window.location.href);
```

**After:**

```typescript
import { Oauth } from '@capawesome-team/capacitor-oauth';

const result = await Oauth.handleRedirectCallback();
```

This is only required on the web. On Android and iOS, the redirect is handled natively. `handleRedirectCallback()` is only available on the web, so guard the call with `Capacitor.getPlatform() === 'web'` if the code also runs on Android and iOS.

### 5. Replace token refresh

**Before:**

```typescript
import { AuthConnect, Auth0Provider } from '@ionic-enterprise/auth';

const provider = new Auth0Provider();
const newResult = await AuthConnect.refreshSession(provider, authResult);
```

**After:**

```typescript
import { Oauth } from '@capawesome-team/capacitor-oauth';

const result = await Oauth.refreshToken({
  issuerUrl: 'https://example.auth0.com',
  clientId: 'YOUR_CLIENT_ID',
  refreshToken: 'YOUR_REFRESH_TOKEN',
});
```

Pass the `refreshToken` value of the stored login result. Store the new result afterwards.

### 6. Replace token state checks

**Before:**

```typescript
import { AuthConnect } from '@ionic-enterprise/auth';

const isExpired = await AuthConnect.isAccessTokenExpired(authResult);
const isAvailable = await AuthConnect.isAccessTokenAvailable(authResult);
const isRefreshAvailable = await AuthConnect.isRefreshTokenAvailable(authResult);
```

**After:**

```typescript
import { Oauth } from '@capawesome-team/capacitor-oauth';

const { isExpired } = await Oauth.isAccessTokenExpired({ accessTokenExpirationDate });
const { isAvailable } = await Oauth.isAccessTokenAvailable({ accessToken });
const { isAvailable: isRefreshAvailable } = await Oauth.isRefreshTokenAvailable({ refreshToken });
```

`accessTokenExpirationDate`, `accessToken`, and `refreshToken` are the fields of the stored login result.

### 7. Replace ID token decoding

**Before:**

```typescript
import { AuthConnect } from '@ionic-enterprise/auth';

const decoded = await AuthConnect.decodeToken('id', authResult);
```

**After:**

```typescript
import { Oauth } from '@capawesome-team/capacitor-oauth';

const { header, payload } = await Oauth.decodeIdToken({ token: idToken });
```

`payload` holds the claims. The token is decoded without verification.

### 8. Replace logout

**Before:**

```typescript
import { AuthConnect, Auth0Provider } from '@ionic-enterprise/auth';

const provider = new Auth0Provider();
await AuthConnect.logout(provider, authResult);
```

**After:**

```typescript
import { Oauth } from '@capawesome-team/capacitor-oauth';

await Oauth.logout({
  issuerUrl: 'https://example.auth0.com',
  idToken: 'YOUR_ID_TOKEN',
  postLogoutRedirectUrl: 'com.example.app://logout',
});
```

Use the old `logoutUrl` value as `postLogoutRedirectUrl`. With version 0.2 of the plugin, `postLogoutRedirectUrl` is required on all platforms, and a call without it rejects. If the old code has no `logoutUrl`, ask the user to register a post-logout redirect URL at the provider, for example `com.example.app://oauth/logout`, and pass it. On Android, a custom scheme must be the one that is set as `appAuthRedirectScheme` (step 1), and an `https` URL needs an App Links intent filter for its path. Delete the stored tokens after the logout. Some providers do not redirect back to the app after a logout. The user then closes the browser by hand, and the call rejects with `USER_CANCELED` although the logout worked.

### 9. Handle sessions that exist

Find out where the app stores the `AuthResult` of Auth Connect (for example in Identity Vault or Secure Storage). The new code expects the result object of the Capawesome plugin, so a stored `AuthResult` does not fit as it is. Choose one of these with the user:

- **Sign in again (recommended).** Delete the stored `AuthResult` at the first app start after the update. Each user signs in once. This is the simplest way.
- **Carry the tokens over.** Read the stored `AuthResult` once at app start, copy its tokens and the expiration time into the new stored format, and delete the old entry. `accessTokenExpirationDate` must be in epoch milliseconds.

If the `AuthResult` is stored in Identity Vault or Secure Storage, migrate that plugin with its own reference file too.

## Troubleshooting

- **`login()` never resolves on iOS, or rejects with `URL does not match the expected redirect URI.`**: The redirect URL that the provider returns does not match `redirectUrl` exactly. The usual cause is a trailing slash.
- **`login()` or `logout()` rejects at once with `USER_CANCELED` on iOS and no browser opens (version 0.2)**: The `redirectUrl` or `postLogoutRedirectUrl` is an `https` URL in the in-app browser. Pass `browserMode: BrowserMode.External`, or use a URL with the custom scheme of the app.
- **`logout()` rejects because `postLogoutRedirectUrl` is missing (version 0.2)**: Pass a post-logout redirect URL that is registered at the provider (step 8).
- **Swift Package Manager cannot resolve the packages of the iOS project (version 0.2)**: Another package of the app depends on AppAuth 2. Version 0.2 of the plugin uses AppAuth 3. Update that package to a version that supports AppAuth 3. For example, Google Sign-In supports AppAuth 3 from version 10.0.0.
- **The Android build complains about `appAuthRedirectScheme`, or the redirect does not come back to the app on Android**: The `appAuthRedirectScheme` placeholder is missing or does not match the scheme of `redirectUrl` (step 1).
- **`handleRedirectCallback()` fails on Android or iOS**: The method is only available on the web (step 4).
- More cases are in the Troubleshooting section of the [OAuth plugin documentation](https://capawesome.io/docs/sdks/capacitor/oauth.md#troubleshooting).

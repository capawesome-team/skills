# Google Sign-In

Unofficial Capacitor plugin to sign in with Google. Supports authentication (ID tokens) and authorization (access tokens, server auth codes).

**Package:** `@capawesome/capacitor-google-sign-in`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/google-sign-in.md

## Installation

```bash
npm install @capawesome/capacitor-google-sign-in@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@0.1`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

On all platforms, the brand must be [verified](https://support.google.com/cloud/answer/13463073) for the app name to be shown on the Sign in with Google consent screen.

### Android

#### OAuth Client

Tell the user to create an **Android** OAuth client in the [Google Cloud Console](https://console.cloud.google.com/apis/credentials), in the same project as the web client:

- **Package name**: the application ID of the app (e.g. `com.example.app`), as defined in `android/app/build.gradle`.
- **SHA-1 certificate fingerprint**: the fingerprint of the certificate that signs the app.

The Android client ID is never passed to the plugin, because `initialize(...)` always receives the **web** client ID. The Android client must still exist and match the app, otherwise the sign-in flow fails.

Which SHA-1 fingerprint to use depends on how the app is signed:

- **Local debug builds**: the fingerprint of the debug keystore. Print it with `keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android`.
- **Builds distributed via Google Play**: the fingerprint of the **app signing key**, not the upload key. It is in the Google Play Console under `Test and release` › `Setup` › `App signing`.

One OAuth client is needed for every fingerprint. A missing fingerprint is the most common cause of a failing sign-in flow.

#### Variables

This project variable can be set in `android/variables.gradle`:

- `$androidxCredentialsVersion` version of `androidx.credentials:credentials` (default: `1.6.0`)

### iOS

Add the following to `ios/App/App/Info.plist`:

```xml
<key>GIDClientID</key>
<string>YOUR_IOS_CLIENT_ID</string>
```

Also add the URL scheme for the iOS client ID:

```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleURLSchemes</key>
    <array>
      <string>com.googleusercontent.apps.YOUR_IOS_CLIENT_ID</string>
    </array>
  </dict>
</array>
```

Replace `YOUR_IOS_CLIENT_ID` with the reversed client ID from Google Cloud Console (e.g. `com.googleusercontent.apps.123456789-abc`).

## Usage

```typescript
import { GoogleSignIn } from '@capawesome/capacitor-google-sign-in';

const initialize = async () => {
  await GoogleSignIn.initialize({
    clientId: '123456789-abc.apps.googleusercontent.com',
    scopes: ['https://www.googleapis.com/auth/userinfo.profile'],
  });
};

const signIn = async () => {
  const result = await GoogleSignIn.signIn();
  console.log(result.idToken);
  console.log(result.userId);
  console.log(result.email);
  console.log(result.displayName);
  console.log(result.accessToken);
  console.log(result.serverAuthCode);
};

const signOut = async () => {
  await GoogleSignIn.signOut();
};
```

### Web Redirect Flow

On Web, `signIn()` redirects to Google OAuth and the promise never resolves. After redirect, call `handleRedirectCallback()`:

```typescript
import { Capacitor } from '@capacitor/core';

const handleRedirectCallback = async () => {
  if (Capacitor.getPlatform() !== 'web') return;
  const result = await GoogleSignIn.handleRedirectCallback();
};
```

### Get an access token (Android and iOS only)

`authorize(...)` gets an access token for the given scopes, for example to call a Google API after the previous access token has expired. No UI is shown if the user has already granted the scopes. Otherwise, the consent screen is shown, so only call this method while the app is in the foreground:

```typescript
import { ErrorCode, GoogleSignIn } from '@capawesome/capacitor-google-sign-in';

const authorize = async () => {
  try {
    const result = await GoogleSignIn.authorize({
      scopes: ['https://www.googleapis.com/auth/drive.appdata'],
    });
    console.log(result.accessToken);
  } catch (error) {
    if (error.code === ErrorCode.AuthorizationCanceled) {
      console.log('The user canceled the authorization flow.');
    }
  }
};
```

## Key Options

### Initialize Options

- `clientId`: Web client ID from Google Cloud Console. Must be a web client ID on all platforms.
- `redirectUrl`: URL to redirect to after OAuth flow (Web only).
- `scopes`: OAuth scopes to request. Enables `accessToken` and `serverAuthCode` in the result.

### Sign-In Options

- `nonce`: Nonce to prevent replay attacks (Android and Web only).

## Notes

- `initialize()` must be called once before any other methods.
- The `idToken` (JWT) must be verified server-side using Google's public keys.
- Exchange `serverAuthCode` on your backend for access and refresh tokens; never exchange it client-side.
- Uses Credential Manager on Android and Google Sign-In SDK on iOS.
- `signOut()` clears credential state on Android, signs out from SDK on iOS, and is a no-op on Web.
- `email`, `displayName`, `givenName`, `familyName` and `imageUrl` in the result of `signIn(...)` can be `null`.
- On Android and iOS, a `signIn(...)` call that is made while another `signIn(...)` or `authorize(...)` call is still running rejects.
- Error codes: `SIGN_IN_CANCELED`, `AUTHORIZATION_CANCELED`, `NO_CREDENTIAL_AVAILABLE`, `PROVIDER_CONFIGURATION_ERROR`. `signIn(...)` rejects with `SIGN_IN_CANCELED` only if the user canceled the sign-in flow. On Android, other failures such as `[16] Account reauth failed.` (for example caused by a wrong SHA-1 fingerprint) reject without an error code and keep the original error message.

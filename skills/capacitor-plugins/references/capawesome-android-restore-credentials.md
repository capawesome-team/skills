# Android Restore Credentials

Capacitor plugin for zero-tap sign-in restoration on Android via the Restore Credentials API of Credential Manager. Creates, gets and clears the restore credential of the app.

**Package:** `@capawesome/capacitor-android-restore-credentials`

**Platforms:** Android
**Documentation:** https://capawesome.io/docs/sdks/capacitor/android-restore-credentials.md

## Installation

```bash
npm install @capawesome/capacitor-android-restore-credentials@0.1
npx cap sync
```

This installs version 0.1, the version for Capacitor 9. This plugin has no version for Capacitor 8 or older.

## Configuration

### Android

Restore credentials require Android 9 (API level 28) or higher with Google Play services 24.22 or higher. No manifest entry, no permission and no Digital Asset Links file is needed.

#### Variables

Optionally define in `android/variables.gradle`:

- `$androidxCredentialsVersion` version of `androidx.credentials:credentials` and `androidx.credentials:credentials-play-services-auth` (default: `1.6.0`)

### iOS

This plugin has no iOS implementation. On iOS and Web, `isAvailable()` resolves with `false` and all other methods reject as unimplemented.

## Usage

The plugin is only the client part. The requests are created and the responses are verified by the server of the app. Replace the placeholder URLs with the endpoints of that server.

```typescript
import {
  AndroidRestoreCredentials,
  ErrorCode,
} from '@capawesome/capacitor-android-restore-credentials';

// Call after the user has signed in, whatever the sign-in method is.
const createRestoreCredential = async () => {
  const { isAvailable } = await AndroidRestoreCredentials.isAvailable();
  if (!isAvailable) {
    return;
  }
  // WebAuthn creation options (`PublicKeyCredentialCreationOptions`) as a JSON string.
  const optionsResponse = await fetch(
    'https://example.com/restore-credential/registration-options',
    { method: 'POST' },
  );
  const requestJson = await optionsResponse.text();
  const { responseJson } =
    await AndroidRestoreCredentials.createRestoreCredential({ requestJson });
  // The server verifies the response and stores the public key.
  await fetch('https://example.com/restore-credential/registration', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: responseJson,
  });
};

// Call when the app starts and the user is not signed in.
const signInWithRestoreCredential = async () => {
  const { isAvailable } = await AndroidRestoreCredentials.isAvailable();
  if (!isAvailable) {
    return;
  }
  // WebAuthn request options (`PublicKeyCredentialRequestOptions`) as a JSON string.
  const optionsResponse = await fetch(
    'https://example.com/restore-credential/authentication-options',
    { method: 'POST' },
  );
  const requestJson = await optionsResponse.text();
  try {
    const { responseJson } =
      await AndroidRestoreCredentials.getRestoreCredential({ requestJson });
    // The server verifies the response and signs the user in.
    await fetch('https://example.com/restore-credential/authentication', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: responseJson,
    });
  } catch (error) {
    if (error.code === ErrorCode.RestoreCredentialNotFound) {
      // The device has no restore credential. Show the sign-in screen.
      return;
    }
    throw error;
  }
};

// Call when the user signs out.
const clearRestoreCredential = async () => {
  await AndroidRestoreCredentials.clearRestoreCredential();
};
```

## Notes

- `isAvailable()` resolves with `true` on Android 9 (API level 28) or higher with Google Play services 24.22 or higher. Where it resolves with `false` on Android, the other methods reject with the error code `UNAVAILABLE`.
- `createRestoreCredential(...)` shows no UI. It backs the restore credential up to the cloud if the device has a backup account and a screen lock. Otherwise it creates a restore credential for this device only, without an error. Pass `skipCloudBackup: true` to always keep it on the device. A device-only restore credential moves by a device-to-device transfer, but not by a restore from a cloud backup.
- `getRestoreCredential(...)` shows no UI. It rejects with the error code `RESTORE_CREDENTIAL_NOT_FOUND` if the device has no restore credential.
- A device holds at most one restore credential per app. A new call of `createRestoreCredential(...)` replaces the old one.
- The server must act as a WebAuthn relying party. A WebAuthn server library such as SimpleWebAuthn can create the options and verify the responses.
- The creation options must contain ES256 (`alg: -7`) in `pubKeyCredParams`. The `challenge` and the `user.id` must be base64url-encoded without padding.
- The request options contain a `challenge` and the `rpId` and no `allowCredentials`. The endpoint for them is called before the user is signed in.
- The user verification flag of both responses is `false`. The server must not require user verification for restore credentials. With SimpleWebAuthn, pass `requireUserVerification: false` to `verifyRegistrationResponse` and `verifyAuthenticationResponse`.
- The origin of both responses is `android:apk-key-hash:<hash>`, where `<hash>` is the base64url-encoded SHA-256 fingerprint of the signing certificate of the app. The server must expect this origin.
- On sign-out, call `clearRestoreCredential()` and delete the stored public key on the server.
- The plugin does not restore during device setup. The app gets the restore credential while it runs, for example on its first start on the new device.
- Error codes: `RESTORE_CREDENTIAL_NOT_FOUND`.

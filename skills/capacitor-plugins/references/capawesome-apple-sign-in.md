# Apple Sign-In

Sign in with Apple using native AuthenticationServices (iOS) and WebView OAuth (Android).

**Package:** `@capawesome/capacitor-apple-sign-in`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/apple-sign-in.md

## Installation

```bash
npm install @capawesome/capacitor-apple-sign-in@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@0.1`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

### iOS

The app needs the **Sign in with Apple** capability. Add its entitlement by the rule in [ios-entitlements.md](ios-entitlements.md):

```xml
<key>com.apple.developer.applesignin</key>
<array>
    <string>Default</string>
</array>
```

### Web

The plugin loads the Apple JS SDK automatically. Configure your Apple Service ID with the correct redirect URL and web domain in the [Apple Developer Portal](https://developer.apple.com/account/resources/identifiers/list/serviceId).

## Usage

### Initialize (Android and Web only)

```typescript
import { AppleSignIn } from '@capawesome/capacitor-apple-sign-in';

await AppleSignIn.initialize({
  clientId: 'com.example.app.signin',
});
```

### Sign in

```typescript
import { AppleSignIn, SignInScope } from '@capawesome/capacitor-apple-sign-in';

const result = await AppleSignIn.signIn({
  scopes: [SignInScope.Email, SignInScope.FullName],
  redirectUrl: 'https://example.com/callback',
  nonce: 'random-nonce',
  state: 'random-state',
});

console.log('User:', result.user);
console.log('ID Token:', result.idToken);
console.log('Authorization Code:', result.authorizationCode);
console.log('Email:', result.email);
console.log('Given Name:', result.givenName);
console.log('Family Name:', result.familyName);
```

## Notes

- `initialize()` must be called before `signIn()` on Android and Web. Not needed on iOS.
- On iOS, `email`, `givenName`, and `familyName` are only provided on the **first** sign-in.
- `redirectUrl` and `state` are only available on Android and Web.
- `realUserStatus` is iOS-only. Values: `LikelyReal`, `Unknown`, `Unsupported`.
- `SignInScope` values: `Email`, `FullName`.
- **Security**: The `idToken` (JWT) must be verified server-side using Apple's public keys. Never use client-side token data for authorization without server verification.
- **Security**: Validate the `state` parameter server-side to protect against CSRF attacks.
- On Android, Apple's sign-in page is rendered in a WebView. Ensure `redirectUrl` uses HTTPS and points to a domain you control.

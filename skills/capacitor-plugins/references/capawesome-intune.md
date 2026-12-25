# Intune

Integrate the Microsoft Intune App SDK for Mobile Application Management (MAM): enroll accounts, read app protection policies and app configuration, and react to selective wipes.

**Package:** `@capawesome/capacitor-intune`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/intune.md

## Installation

```bash
npm install @capawesome/capacitor-intune@0.2
npx cap sync
```

This installs version 0.2, the version for Capacitor 9. In a Capacitor 8 project, use `@0.1`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

**Requires third-party setup:** a Microsoft Intune tenant with Intune licenses and an app registration in [Microsoft Entra ID](https://entra.microsoft.com/). Note the **Application (client) ID** and register the platform-specific redirect URIs (see below). The scopes passed to `acquireToken(...)` must be exposed or granted on that app registration. The Intune App SDKs are proprietary Microsoft software; the plugin does not bundle them but downloads them from Microsoft's repositories at build/install time.

## Configuration

### Android

#### Repositories

**Required.** The Intune App SDK and one dependency of MSAL are not available on Maven Central. Add both repositories to the `allprojects` block of `android/build.gradle`:

```diff
 allprojects {
     repositories {
         google()
         mavenCentral()
+        ivy {
+            url = 'https://raw.githubusercontent.com/microsoftconnect/ms-intune-app-sdk-android'
+            patternLayout { artifact '[revision]/[artifact].[ext]' }
+            metadataSources { artifact() }
+            content { includeGroup 'com.microsoft.intune.mam' }
+        }
+        maven { url = 'https://pkgs.dev.azure.com/MicrosoftDeviceSDK/DuoSDK-Public/_packaging/Duo-SDK-Feed/maven/v1' }
     }
 }
```

#### MAM Build Plugin

**Required.** The SDK rewrites the Android base classes of the app and all Capacitor plugins. Only the app module can apply it. Add to the `buildscript` block of `android/build.gradle`:

```groovy
repositories {
    ivy {
        url 'https://raw.githubusercontent.com/microsoftconnect/ms-intune-app-sdk-android'
        patternLayout { artifact '[revision]/GradlePlugin/[artifact].[ext]' }
        metadataSources { artifact() }
        content { includeGroup 'com.microsoft.intune.mam.build' }
    }
}
dependencies {
    classpath 'org.javassist:javassist:3.29.2-GA'
    classpath 'com.microsoft.intune.mam.build:com.microsoft.intune.mam.build:12.4.0@jar'
}
```

Then in `android/app/build.gradle`: `apply plugin: 'com.microsoft.intune.mam'`.

#### Application Class

Set the ready-made class in the `application` tag of `android/app/src/main/AndroidManifest.xml`:

```xml
<application
    android:name="io.capawesome.capacitorjs.plugins.intune.IntuneApplication"
    android:enableOnBackInvokedCallback="false"
    ...>
```

If the app already has a custom `Application` class, call `Intune.initialize(this)` in `onCreate()` instead. Disabling predictive back gestures is recommended — the SDK does not support them yet.

#### MSAL Configuration

Create `android/app/src/main/res/raw/auth_config.json`:

```json
{
  "client_id": "YOUR_CLIENT_ID",
  "authorization_user_agent": "DEFAULT",
  "redirect_uri": "msauth://YOUR_PACKAGE_NAME/YOUR_BASE64_URL_ENCODED_PACKAGE_SIGNATURE",
  "account_mode": "MULTIPLE",
  "broker_redirect_uri_registered": true,
  "client_capabilities": "protapp",
  "authorities": [
    {
      "type": "AAD",
      "audience": {
        "type": "AzureADMultipleOrgs"
      }
    }
  ]
}
```

The `client_capabilities` entry declares that the app supports App Protection Conditional Access. On iOS, the plugin declares it automatically. Generate the signature hash with `keytool -exportcert -alias YOUR_KEY_ALIAS -keystore YOUR_KEYSTORE | openssl sha1 -binary | openssl base64`.

Register the same redirect URI as an **Android** platform redirect URI in Microsoft Entra, and add the MSAL activity to the `application` tag:

```xml
<activity android:name="com.microsoft.identity.client.BrowserTabActivity" android:exported="true">
  <intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="msauth" android:host="YOUR_PACKAGE_NAME" android:path="/YOUR_BASE64_ENCODED_PACKAGE_SIGNATURE" />
  </intent-filter>
</activity>
```

#### Gradle Properties

Add `android.enableResourceOptimizations=false` to `android/gradle.properties` — without it, release builds may report `MAM Enabled: No` in the diagnostic console.

#### Company Portal

App protection policies are only applied when the Company Portal app is installed on the device (the user does not need to sign in). Without it, the app behaves as unmanaged.

### iOS

The Microsoft Intune App SDK for iOS requires **iOS 18.0+** as deployment target and **Xcode 27**. Both CocoaPods and Swift Package Manager are supported.

#### Deployment Target

In `ios/App/App.xcodeproj/project.pbxproj`, replace **all** `IPHONEOS_DEPLOYMENT_TARGET` values lower than `18.0` with `18.0`. Leave a value of `18.0` or higher as it is:

```diff
-IPHONEOS_DEPLOYMENT_TARGET = 16.0;
+IPHONEOS_DEPLOYMENT_TARGET = 18.0;
```

If `ios/App/Podfile` exists, the project uses CocoaPods. Also set the platform in `ios/App/Podfile`:

```ruby
platform :ios, '18.0'
```

If the project uses Swift Package Manager, also set the Swift tools version to `6.0` or higher in the Capacitor configuration file (`capacitor.config.json` or `capacitor.config.ts`). Each iOS version needs a minimum Swift tools version: iOS 18 needs `6.0`, iOS 26 needs `6.2` and iOS 27 needs `6.4`. This option is experimental in Capacitor:

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "swiftToolsVersion": "6.0"
      }
    }
  }
}
```

Then run `npx cap sync`. The Capacitor CLI writes the deployment target and the Swift tools version into `ios/App/CapApp-SPM/Package.swift`. Never edit that file by hand.

#### Info.plist

Add to `ios/App/App/Info.plist` (the keys keep their legacy `ADAL` names). The plugin also configures MSAL from these values, so no separate MSAL config is needed:

```xml
<key>IntuneMAMSettings</key>
<dict>
    <key>ADALAuthority</key>
    <string>https://login.microsoftonline.com/YOUR_TENANT_ID</string>
    <key>ADALClientId</key>
    <string>YOUR_CLIENT_ID</string>
    <key>ADALRedirectUri</key>
    <string>msauth.YOUR_BUNDLE_ID://auth</string>
</dict>
```

Also add to the same file. The Face ID description is needed because app protection policies may require biometric unlock:

```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLName</key>
        <string>MSAL</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>msauth.YOUR_BUNDLE_ID</string>
        </array>
    </dict>
</array>
<key>LSApplicationQueriesSchemes</key>
<array>
    <string>msauthv2</string>
    <string>msauthv3</string>
    <string>http-intunemam</string>
    <string>https-intunemam</string>
</array>
<key>NSFaceIDUsageDescription</key>
<string>This app uses Face ID to secure corporate data.</string>
```

If `CFBundleURLTypes` or `LSApplicationQueriesSchemes` already exist, add only the new entries to the existing arrays.

Register `msauth.YOUR_BUNDLE_ID://auth` as an **iOS/macOS** platform redirect URI in Microsoft Entra. No `AppDelegate` changes are required.

#### Keychain Sharing

Enable the **Keychain Sharing** capability and add these groups in this order: your bundle ID, `com.microsoft.intune.mam`, `com.microsoft.adalcache`.

## Usage

### Sign in and enroll an account

```typescript
import { Intune } from '@capawesome/capacitor-intune';

await Intune.addListener('enrollmentChange', (event) => {
  console.log('Enrollment status:', event.status);
});
const { accountId } = await Intune.acquireToken({
  scopes: ['https://graph.microsoft.com/.default'],
});
await Intune.registerAndEnrollAccount({ accountId });
```

### Read the app protection policy and app configuration

```typescript
import { Intune } from '@capawesome/capacitor-intune';

const { account } = await Intune.getEnrolledAccount();
if (account) {
  const policy = await Intune.getPolicy({ accountId: account.accountId });
  // pinRequired, screenCaptureAllowed, saveToPersonalStorageAllowed, ...
  const { values } = await Intune.getAppConfig({ accountId: account.accountId });
  console.log('Server URL:', values['com.example.serverUrl']);
}
```

### Handle selective wipe

```typescript
import { Intune } from '@capawesome/capacitor-intune';

await Intune.addListener('wipeRequested', async () => {
  localStorage.clear();
  sessionStorage.clear();
  const databases = await indexedDB.databases();
  for (const database of databases) {
    if (database.name) indexedDB.deleteDatabase(database.name);
  }
});
```

## Notes

- Most host app changes can be automated with [Trapeze](https://trapeze.dev/). The README ships a ready-made `trapeze.yaml`. Trapeze cannot edit `gradle.properties`. The `Podfile` platform and the Swift tools version must also be set manually. The Gradle insertions are not idempotent, so run them only once.
- Policy **enforcement** (PIN, encryption, copy/paste, screenshots) happens automatically inside the SDK once the native integration is in place. The JS API only covers enrollment, introspection, and web storage cleanup.
- `loginAndEnrollAccount()` and the `wipe` option of `unenrollAccount(...)` are iOS-only. On Android, use `acquireToken(...)` + `registerAndEnrollAccount(...)` instead.
- More methods: `acquireTokenSilent(...)`, `remediateCompliance(...)` (App Protection Conditional Access), `protectFile(...)`, `decryptFile(...)`, `isFileEncrypted(...)`, `getSdkVersion()` and `showDiagnosticConsole()`. See the documentation page for their options.
- The `wipeRequested` event is persisted and replayed on the next launch if no listener was registered, and may be delivered more than once — keep the handler idempotent.
- Microsoft blocks apps that ship outdated Intune App SDK versions, which is why the plugin tracks the current SDK line and requires iOS 18.
- This plugin covers the **MAM channel** (no device enrollment). For the MDM channel use the [Managed Configurations](https://capawesome.io/docs/sdks/capacitor/managed-configurations.md) plugin.
- Microsoft's `IntuneMAMConfigurator` tool (shipped with the iOS SDK repo) applies the minimum required `Info.plist`/entitlements changes and is idempotent — recommended before shipping.
- No web implementation; all methods reject with `unimplemented` on the web. This project is not affiliated with or endorsed by Microsoft Corporation.

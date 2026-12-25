# Share Target

Receive content such as text, links, and files from other apps.

**Package:** `@capawesome-team/capacitor-share-target`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/share-target.md
**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-share-target@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Android

#### Intent Filters

Add intent filters inside the `<activity>` tag of the main activity (`MainActivity`) in `android/app/src/main/AndroidManifest.xml`. The activity must have `android:exported="true"`. `android:launchMode="singleTask"` is recommended, so that a share does not create a second instance of the app. Keep the intent filters and attributes that the activity already has:

```xml
<activity
    android:name=".MainActivity"
    android:exported="true"
    android:launchMode="singleTask">
    <!-- Text, URLs and other text-based content -->
    <intent-filter>
        <action android:name="android.intent.action.SEND" />
        <category android:name="android.intent.category.DEFAULT" />
        <data android:mimeType="text/plain" />
    </intent-filter>
    <!-- A single image -->
    <intent-filter>
        <action android:name="android.intent.action.SEND" />
        <category android:name="android.intent.category.DEFAULT" />
        <data android:mimeType="image/*" />
    </intent-filter>
    <!-- Multiple images -->
    <intent-filter>
        <action android:name="android.intent.action.SEND_MULTIPLE" />
        <category android:name="android.intent.category.DEFAULT" />
        <data android:mimeType="image/*" />
    </intent-filter>
</activity>
```

Add more intent filters for other MIME types as needed (e.g., `video/*`, `application/pdf`).

#### Variables

Optional variable in `android/variables.gradle`:

- `$androidxExifInterfaceVersion` version of `androidx.exifinterface:exifinterface` (default: `1.4.2`)

### iOS

On iOS the main app cannot receive shared content directly. A Share Extension takes the content, stores it in an App Group and opens the main app through a URL scheme. The setup has four parts: the URL scheme, the Share Extension, the App Group and the `iosAppGroupId` option. All four are needed for every kind of content, also for text.

#### URL Scheme

Add a URL scheme to `ios/App/App/Info.plist`. If the `CFBundleURLTypes` array already exists, add the `<dict>` entry to it:

```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>YOUR_URL_SCHEME</string>
        </array>
    </dict>
</array>
```

Replace `YOUR_URL_SCHEME` with your desired scheme (e.g., `myapp`). The share extension opens the app with the URL `myapp://share-target`.

#### Share Extension

A new target can only be created in Xcode. Ask the user to do steps 1 and 2. Then do steps 3 and 4.

1. In Xcode, go to `File` > `New` > `Target...`, select `Share Extension`, name it `AppShare` and click `Finish`. If Xcode asks to activate the new scheme, choose "Don't Activate".
2. Delete `MainInterface.storyboard` of the new target **in Xcode**.
3. Replace the content of the `Info.plist` file of the share extension (usually `ios/App/AppShare/Info.plist`) with this. Adjust the `NSExtensionActivationRule` keys to the content types the app supports:

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
   <plist version="1.0">
   <dict>
       <key>NSExtension</key>
       <dict>
           <key>NSExtensionAttributes</key>
           <dict>
               <key>NSExtensionActivationRule</key>
               <dict>
                   <key>NSExtensionActivationDictionaryVersion</key>
                   <integer>2</integer>
                   <key>NSExtensionActivationSupportsText</key>
                   <true/>
                   <key>NSExtensionActivationSupportsWebURLWithMaxCount</key>
                   <integer>10</integer>
                   <key>NSExtensionActivationSupportsFileWithMaxCount</key>
                   <integer>10</integer>
                   <key>NSExtensionActivationSupportsImageWithMaxCount</key>
                   <integer>10</integer>
                   <key>NSExtensionActivationSupportsMovieWithMaxCount</key>
                   <integer>10</integer>
                   <key>NSExtensionActivationSupportsWebPageWithMaxCount</key>
                   <integer>1</integer>
               </dict>
           </dict>
           <key>NSExtensionPrincipalClass</key>
           <string>AppShare.ShareViewController</string>
           <key>NSExtensionPointIdentifier</key>
           <string>com.apple.share-services</string>
       </dict>
   </dict>
   </plist>
   ```

4. Replace the content of `ShareViewController.swift` of the share extension (usually `ios/App/AppShare/ShareViewController.swift`) with the code from the "Share Extension" section of https://capawesome.io/docs/sdks/capacitor/share-target.md. The code is too long to repeat here. Fetch the page and copy the Swift block that starts with `import MobileCoreServices`. The right block declares the constants `appGroupIdentifier`, `pendingShareFileName`, `sharedFilesDirectoryName` and `urlScheme` in the class `ShareViewController`. In the copied code, replace `<YOUR_URL_SCHEME>` with the URL scheme from above and `<YOUR_APP_IDENTIFIER>` with the app identifier (e.g. `com.example.app`). Keep the `group.` prefix.

The plugin receives the URL that the share extension opens from Capacitor. Do not add code for it to `AppDelegate.swift`, `SceneDelegate.swift` or `App.swift` of the app. The plugin ignores a share from a share extension that does not store the content in the App Group.

#### App Groups Capability

Both the main app target and the share extension target need the "App Groups" capability with the same app group, in the format `group.<YOUR_APP_IDENTIFIER>` (e.g., `group.com.example.app`). The share extension passes all shared content to the app through this App Group. The capability is added in Xcode under "Signing & Capabilities" for each of the two targets. Ask the user to do this.

#### Plugin Configuration

Set the `iosAppGroupId` option to the identifier of the App Group. It is required on iOS. It must be the same value as the `appGroupIdentifier` constant in `ShareViewController.swift`. The plugin reads the shared content from the container of this App Group.

In `capacitor.config.json`:

```json
{
  "plugins": {
    "ShareTarget": {
      "iosAppGroupId": "group.com.example.app"
    }
  }
}
```

In `capacitor.config.ts`:

```typescript
/// <reference types="@capawesome-team/capacitor-share-target" />

import { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  plugins: {
    ShareTarget: {
      iosAppGroupId: 'group.com.example.app',
    },
  },
};

export default config;
```

Then run `npx cap sync`.

### Web

The Web needs a Progressive Web App (PWA) with a web manifest and a service worker.

Add a `share_target` entry to the web manifest (`manifest.json`):

```json
{
  "share_target": {
    "action": "/_share-target",
    "method": "POST",
    "enctype": "multipart/form-data",
    "params": {
      "title": "title",
      "text": "text",
      "url": "url",
      "files": [
        {
          "name": "files",
          "accept": ["*/*"]
        }
      ]
    }
  }
}
```

Create a service worker file `sw.js` in the root directory of the project with the code from the "Service Worker" section of https://capawesome.io/docs/sdks/capacitor/share-target.md. It handles `POST` requests to `/_share-target` and serves the shared files under `/_share-file/`. Its `handleShareTarget` function stores the shared content in the cache `capawesome_capacitor_share_target_pending_share` under the key `/pending-share` and then redirects to `/`. The plugin reads the content from this cache. It ignores a share from a service worker that does not store the content there. Then register the service worker in the main JavaScript file:

```javascript
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js');
}
```

## Usage

```typescript
import { Capacitor } from '@capacitor/core';
import { ShareTarget } from '@capawesome-team/capacitor-share-target';

await ShareTarget.addListener('shareReceived', (event) => {
  console.log('Share received:', event);

  if (event.files) {
    event.files.forEach(async (file) => {
      const webPath = Capacitor.convertFileSrc(file.uri);
      const response = await fetch(webPath);
      const blob = await response.blob();
      // Process the file...
    });
  }
});
```

## Notes

- The `shareReceived` event provides `title`, `texts`, and `files` properties.
- Each shared file has `uri`, `name`, and `mimeType` properties.
- On Android and iOS, load a shared file with `Capacitor.convertFileSrc(file.uri)` and `fetch`. On the Web, `file.uri` is a cached file URL that can be fetched directly.
- On Web, this plugin requires a PWA with a `share_target` in the web manifest and a service worker to intercept share requests.
- On iOS, `file.uri` is a file URI or a base64 encoded data URL.
- The plugin does not delete shared files. On iOS they stay in the App Group until the app deletes them. On Android the app has access to a shared file only for a limited time, so copy a file that is needed later.
- The shared content comes from another app or website. Check it before use.

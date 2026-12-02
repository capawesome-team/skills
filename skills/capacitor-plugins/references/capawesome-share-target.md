# Share Target

Receive content such as text, links, and files from other apps.

**Package:** `@capawesome-team/capacitor-share-target`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/share-target/
**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-share-target
npx cap sync
```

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

#### Proguard

If using Proguard, add to `android/app/proguard-rules.pro`:

```
-keep class io.capawesome.capacitorjs.plugins.** { *; }
```

#### Variables

Optional variable in `android/variables.gradle`:

- `$androidxExifInterfaceVersion` version of `androidx.exifinterface:exifinterface` (default: `1.4.2`)

### iOS

On iOS the main app cannot receive shared content directly. A Share Extension takes the content and opens the main app through a URL scheme, with the content as URL parameters.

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

Replace `YOUR_URL_SCHEME` with your desired scheme (e.g., `myapp`). The app can then be opened with URLs like `myapp://?text=Hello%20World`.

#### Share Extension

A new target can only be created in Xcode. Ask the user to do steps 1 and 2. Then do steps 3 to 5.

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

4. Replace the content of `ShareViewController.swift` of the share extension (usually `ios/App/AppShare/ShareViewController.swift`) with the code from the "Share Extension" section of https://capawesome.io/docs/sdks/capacitor/share-target/. The code is too long to repeat here. Fetch the page and copy the Swift block that starts with `import MobileCoreServices`. In the copied code, replace `<YOUR_URL_SCHEME>` with the URL scheme from above and `<YOUR_APP_IDENTIFIER>` with the app identifier (e.g. `com.example.app`). Keep the `group.` prefix.
5. Pass the URLs that the share extension opens to the plugin. Check which file to change:

   - If `ios/App/App/SceneDelegate.swift` exists, the app uses the UIScene lifecycle (default since Capacitor 8.5). Change that file:

     ```diff
     + import ShareTargetPlugin

      func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
          guard let windowScene = scene as? UIWindowScene else { return }

          window = UIWindow(windowScene: windowScene)
          window?.rootViewController = CAPBridgeViewController()
          window?.makeKeyAndVisible()

     +    // Handle share target URLs that launched the app
     +    for context in connectionOptions.urlContexts {
     +        let _ = ShareTargetPlugin.handleOpenUrl(context.url)
     +    }
     +
          SceneDelegateProxy.shared.scene(scene, willConnectTo: session, options: connectionOptions)
      }

      func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
     +    // Handle share target URLs
     +    for context in URLContexts {
     +        let _ = ShareTargetPlugin.handleOpenUrl(context.url)
     +    }
     +
          SceneDelegateProxy.shared.scene(scene, openURLContexts: URLContexts)
      }
     ```

   - Otherwise change `ios/App/App/AppDelegate.swift`:

     ```diff
     + import ShareTargetPlugin

      func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey: Any] = [:]) -> Bool {
     +    // Handle share target URLs
     +    let _ = ShareTargetPlugin.handleOpenUrl(url)
     +
          return ApplicationDelegateProxy.shared.application(app, open: url, options: options)
      }
     ```

   If `ios/App/Podfile` exists, the project uses CocoaPods. Then import `CapawesomeTeamCapacitorShareTarget` instead of `ShareTargetPlugin`:

   ```diff
   + import CapawesomeTeamCapacitorShareTarget
   ```

#### App Groups Capability

Only needed to receive files (images, videos) and not only text. Both the main app target and the share extension target need the "App Groups" capability with the same app group, in the format `group.<YOUR_APP_IDENTIFIER>` (e.g., `group.com.example.app`). The capability is added in Xcode under "Signing & Capabilities" for each of the two targets. Ask the user to do this.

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

Create a service worker file `sw.js` in the root directory of the project with the code from the "Service Worker" section of https://capawesome.io/docs/sdks/capacitor/share-target/. It handles `POST` requests to `/_share-target` and serves the shared files under `/_share-file/`. Then register it in the main JavaScript file:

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

# iOS Entitlements

One rule for every plugin that needs an entitlement on iOS. The reference file of the plugin names the key, its value and the capability. Follow these steps in this order to add the key.

## 1. Check whether the app has an entitlements file

```bash
grep -c CODE_SIGN_ENTITLEMENTS ios/App/App.xcodeproj/project.pbxproj
```

## 2. The count is above `0`

The app has an entitlements file. Read its path from that line:

```bash
grep CODE_SIGN_ENTITLEMENTS ios/App/App.xcodeproj/project.pbxproj
```

The path is relative to `ios/App/`. For example, `App/App.entitlements` is the file `ios/App/App/App.entitlements`. Add the key and its value to the top-level `<dict>` of that file. If the key exists already, add only the values that are missing. Do not create a second file. If the lines name more than one file, add the key to each of them.

## 3. The count is `0`

The app has no entitlements file. Check the anchor:

```bash
grep -c 'INFOPLIST_FILE = App/Info.plist;' ios/App/App.xcodeproj/project.pbxproj
```

**It prints `2`.** The project matches the Capacitor template. Do both changes:

1. Create `ios/App/App/App.entitlements` with this content. Put every key and value that the reference file names between `<dict>` and `</dict>`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
</dict>
</plist>
```

2. In `ios/App/App.xcodeproj/project.pbxproj`, add one line directly above **each** of the two `INFOPLIST_FILE = App/Info.plist;` lines. Give the new line the same indentation as the line below it, which is four tab characters:

```diff
+				CODE_SIGN_ENTITLEMENTS = App/App.entitlements;
 				INFOPLIST_FILE = App/Info.plist;
```

Then check the result. The first command must print `2`. The second works on macOS only and must print `OK`:

```bash
grep -c 'CODE_SIGN_ENTITLEMENTS = App/App.entitlements;' ios/App/App.xcodeproj/project.pbxproj
plutil -lint ios/App/App/App.entitlements
```

**It prints another number.** The project differs from the template. Do not edit `project.pbxproj` and do not create the file. Ask the user to add the capability in Xcode (target App, Signing & Capabilities, + Capability). Then start again at step 1.

## 4. Manual signing

With manual signing, for example a build with an uploaded provisioning profile, the capability must also be enabled for the App ID in the Apple Developer portal, and the provisioning profile must be created again.

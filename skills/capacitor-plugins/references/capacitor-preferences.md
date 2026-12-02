# Preferences

Key/value storage for lightweight persistent data. Not a database replacement.

**Package:** `@capacitor/preferences`

**Platforms:** Android (SharedPreferences), iOS (UserDefaults), Web (localStorage)
**Documentation:** https://capacitorjs.com/docs/apis/preferences

## Installation

```bash
npm install @capacitor/preferences@8
npx cap sync
```

This installs version 8, the version for Capacitor 8. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@7` for Capacitor 7 and `@6` for Capacitor 6. Without a version, npm installs version 9, which fails in a Capacitor 8 project.

## Configuration

### iOS

Apple requires a privacy manifest entry for this plugin. The file is `ios/App/PrivacyInfo.xcprivacy`.

If the file exists, add this `dict` to its `NSPrivacyAccessedAPITypes` array:

```xml
<dict>
  <key>NSPrivacyAccessedAPIType</key>
  <string>NSPrivacyAccessedAPICategoryUserDefaults</string>
  <key>NSPrivacyAccessedAPITypeReasons</key>
  <array>
    <string>CA92.1</string>
  </array>
</dict>
```

If the file does not exist, create `ios/App/PrivacyInfo.xcprivacy` with this content. The file must also be part of the Xcode project. See https://capacitorjs.com/docs/ios/privacy-manifest and ask the user to add it in Xcode.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>NSPrivacyAccessedAPITypes</key>
    <array>
      <dict>
        <key>NSPrivacyAccessedAPIType</key>
        <string>NSPrivacyAccessedAPICategoryUserDefaults</string>
        <key>NSPrivacyAccessedAPITypeReasons</key>
        <array>
          <string>CA92.1</string>
        </array>
      </dict>
    </array>
  </dict>
</plist>
```

## Usage

```typescript
import { Preferences } from '@capacitor/preferences';

await Preferences.set({ key: 'name', value: JSON.stringify({ first: 'John' }) });
const { value } = await Preferences.get({ key: 'name' });
await Preferences.remove({ key: 'name' });
await Preferences.clear();
const { keys } = await Preferences.keys();
```

## Notes

- Only supports string values; use JSON serialization for complex types.
- Stored data is cleared if the app is uninstalled.
- `configure({ group })` sets the preferences group. The group `NativeStorage` is compatible with `cordova-plugin-nativestorage`.
- `migrate()` and `removeOld()` move and remove data of the Capacitor 2 Storage plugin.

# Filesystem

Node.js-like API for device file operations (read, write, delete, manage files and directories).

**Package:** `@capacitor/filesystem`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/filesystem

## Installation

```bash
npm install @capacitor/filesystem@8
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
  <string>NSPrivacyAccessedAPICategoryFileTimestamp</string>
  <key>NSPrivacyAccessedAPITypeReasons</key>
  <array>
    <string>C617.1</string>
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
        <string>NSPrivacyAccessedAPICategoryFileTimestamp</string>
        <key>NSPrivacyAccessedAPITypeReasons</key>
        <array>
          <string>C617.1</string>
        </array>
      </dict>
    </array>
  </dict>
</plist>
```

Optional. Only to make the files appear in the Files app. Add to `ios/App/App/Info.plist`:

```xml
<key>UIFileSharingEnabled</key>
<true/>
<key>LSSupportsOpeningDocumentsInPlace</key>
<true/>
```

### Android

Only for `Directory.Documents` or `Directory.ExternalStorage` on Android 10 and older. Add to `android/app/src/main/AndroidManifest.xml` before `<application>`:

```xml
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

Large files may need `android:largeHeap="true"` on the `<application>` tag of `android/app/src/main/AndroidManifest.xml`.

## Usage

```typescript
import { Filesystem, Directory, Encoding } from '@capacitor/filesystem';

await Filesystem.writeFile({
  path: 'secrets/text.txt',
  data: 'Hello',
  directory: Directory.Documents,
  encoding: Encoding.UTF8,
  recursive: true,
});

const contents = await Filesystem.readFile({
  path: 'secrets/text.txt',
  directory: Directory.Documents,
  encoding: Encoding.UTF8,
});

await Filesystem.mkdir({
  path: 'secrets/archive',
  directory: Directory.Documents,
  recursive: true,
});

const { files } = await Filesystem.readdir({
  path: 'secrets',
  directory: Directory.Documents,
});

const { uri } = await Filesystem.getUri({
  path: 'secrets/text.txt',
  directory: Directory.Documents,
});
```

## Notes

- Available directories: Documents, Data, Library, Cache, External, ExternalStorage, ExternalCache, LibraryNoCloud, Temporary.
- `Directory.ExternalStorage` is only available on Android 9 or older. On Android 11 and newer, `Directory.Documents` only gives access to files and folders that the app created.
- Leave out `directory` to use a full `file://` path. On Android, `content://` paths can be read.
- Without `encoding`, data is read and written as binary. Pass and receive it base64 encoded. Use `Encoding.UTF8` for text.
- `checkPermissions()` / `requestPermissions()` are only required on Android for `Directory.Documents` or `Directory.ExternalStorage`.
- `readFileInChunks()` (since 7.1.0) and the `offset` and `length` options of `readFile()` (since 8.1.0) are native only.
- `downloadFile()` is deprecated since 7.1.0; use `@capacitor/file-transfer` instead (see [capacitor-file-transfer.md](capacitor-file-transfer.md)).
- Since 7.1.0, native errors have codes from `OS-PLUG-FILE-0004` to `OS-PLUG-FILE-0013`.

# MLKit Digital Ink Recognition

Unofficial Capacitor plugin for ML Kit Digital Ink Recognition. Recognizes handwritten text and hand-drawn shapes from stroke coordinates on the device.

**Package:** `@capacitor-mlkit/digital-ink-recognition`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/digital-ink-recognition.md

## Installation

On iOS, version 9 of the plugin supports CocoaPods and Swift Package Manager (SPM). Version 8 and older support CocoaPods only. In a Capacitor 8 project with SPM, the plugin is left out of the iOS app: tell the user this before the install and ask whether to go on. Check the iOS project before the install:

- `ios/App/Podfile` exists: the project uses CocoaPods. CocoaPods is the supported way to use this plugin on iOS, because Google ships ML Kit only for CocoaPods. Go on.
- `ios/App/CapApp-SPM/Package.swift` exists: the project uses SPM. Support for SPM is experimental. Google ships no Swift packages for ML Kit. With SPM the plugin loads ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of the plugin. Its binaries are rebuilt and changed by a third party and may stop working at any time. Tell the user this and install the plugin only after the user's yes.
- No `ios/` directory exists and the user wants iOS: Capacitor creates new iOS projects with SPM by default. For the supported setup, add the iOS platform with CocoaPods: `npx cap add ios --packagemanager CocoaPods`. Do not do this if `package.json` lists a `@capacitor-firebase/*` plugin in version 9, because such an app must use SPM.

An app that also uses a Capacitor Firebase plugin (`@capacitor-firebase/*`) in version 9 must use SPM, because version 9 of the Capacitor Firebase plugins does not support CocoaPods. Such an app gets ML Kit through the experimental package above. This combination was tested only with `@capacitor-mlkit/barcode-scanning` and Firebase iOS SDK 13.3.0. There the two build and run together without an extra step.

```bash
npm install @capacitor-mlkit/digital-ink-recognition@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. This plugin has no version for Capacitor 7 or older.

## Configuration

### Android

No configuration required.

### iOS

With CocoaPods there is no step.

With SPM, so only if `ios/App/CapApp-SPM/Package.swift` exists, the app must include this resource bundle of ML Kit:

- `MLKitDigitalInkRecognition_resource.bundle`

Check whether the Xcode project knows the bundle:

```bash
grep -c "MLKitDigitalInkRecognition_resource.bundle" ios/App/App.xcodeproj/project.pbxproj
```

If the result is `0`, ask the user to do this: download the bundle as a zip file from the [release page of google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm/releases/tag/9.0.4) and unzip it. Then add the bundle to the app target in Xcode, so that it is listed under **Build Phases** > **Copy Bundle Resources**.

## Usage

```typescript
import { DigitalInkRecognition } from '@capacitor-mlkit/digital-ink-recognition';
import type { Stroke } from '@capacitor-mlkit/digital-ink-recognition';

await DigitalInkRecognition.downloadModel({ languageTag: 'en-US' });

const strokes: Stroke[] = [{ points: [{ x: 100, y: 50, t: Date.now() }] }];

const { candidates } = await DigitalInkRecognition.recognize({
  languageTag: 'en-US',
  strokes,
  writingArea: { width: 300, height: 100 },
});
console.log(candidates[0]?.text);

const { languageTags } = await DigitalInkRecognition.getDownloadedModels();
await DigitalInkRecognition.deleteDownloadedModel({ languageTag: 'en-US' });
```

## Notes

- All methods are Android/iOS only.
- The plugin renders nothing. Capture the strokes with a drawing surface of the app, for example a canvas with pointer events. Each point is `{ x, y, t }` with `t` as a timestamp in milliseconds.
- A per-language model must be downloaded before recognition. Languages are raw BCP-47 tags (e.g. `en-US`).
- Use the shape model tag `zxx-Zsym-x-autodraw` to recognize hand-drawn shapes, or `zxx-Zsym-x-emoji` for emojis.
- `recognize()` throws `ErrorCode.ModelNotDownloaded` if the model is missing and `ErrorCode.UnsupportedLanguageTag` for unknown tags.

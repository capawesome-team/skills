# MLKit Language Identification

Unofficial Capacitor plugin for ML Kit Language Identification. Determines the language of a string of text on the device.

**Package:** `@capacitor-mlkit/language-identification`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/language-identification.md

## Installation

On iOS, version 9 of the plugin supports CocoaPods and Swift Package Manager (SPM). Version 8 and older support CocoaPods only. In a Capacitor 8 project with SPM, the plugin is left out of the iOS app: tell the user this before the install and ask whether to go on. Check the iOS project before the install:

- `ios/App/Podfile` exists: the project uses CocoaPods. CocoaPods is the supported way to use this plugin on iOS, because Google ships ML Kit only for CocoaPods. Go on.
- `ios/App/CapApp-SPM/Package.swift` exists: the project uses SPM. Support for SPM is experimental. Google ships no Swift packages for ML Kit. With SPM the plugin loads ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of the plugin. Its binaries are rebuilt and changed by a third party and may stop working at any time. Tell the user this and install the plugin only after the user's yes.
- No `ios/` directory exists and the user wants iOS: Capacitor creates new iOS projects with SPM by default. For the supported setup, add the iOS platform with CocoaPods: `npx cap add ios --packagemanager CocoaPods`. Do not do this if `package.json` lists a `@capacitor-firebase/*` plugin in version 9, because such an app must use SPM.

An app that also uses a Capacitor Firebase plugin (`@capacitor-firebase/*`) in version 9 must use SPM, because version 9 of the Capacitor Firebase plugins does not support CocoaPods. Such an app gets ML Kit through the experimental package above. This combination was tested only with `@capacitor-mlkit/barcode-scanning` and Firebase iOS SDK 13.3.0. There the two build and run together without an extra step.

```bash
npm install @capacitor-mlkit/language-identification@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. This plugin has no version for Capacitor 7 or older.

## Configuration

### Android

No configuration required.

### iOS

No configuration required.

## Usage

```typescript
import { LanguageIdentification } from '@capacitor-mlkit/language-identification';

const { language } = await LanguageIdentification.identifyLanguage({
  text: 'Wie geht es dir?',
});
// `language` is a BCP-47 tag (e.g. `de`) or `und` if undetermined

const { identifiedLanguages } = await LanguageIdentification.identifyPossibleLanguages({
  text: 'Wie geht es dir?',
});
for (const item of identifiedLanguages) {
  console.log(item.language, item.confidence);
}
```

## Notes

- `identifyLanguage(...)` and `identifyPossibleLanguages(...)` are only available on Android and iOS; there is no web implementation.
- `identifyLanguage()` returns `und` when no language passes the `confidenceThreshold` (default `0.5`).
- `identifyPossibleLanguages()` returns all candidates above its `confidenceThreshold` (default `0.01`).

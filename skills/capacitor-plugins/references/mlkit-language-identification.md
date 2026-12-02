# MLKit Language Identification

Unofficial Capacitor plugin for ML Kit Language Identification. Determines the language of a string of text on the device.

**Package:** `@capacitor-mlkit/language-identification`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/language-identification/

## Installation

On iOS the plugin supports only CocoaPods, because the ML Kit SDK does not support Swift Package Manager (SPM). Check before the install:

- If `ios/App/Podfile` exists, the project uses CocoaPods. Go on.
- If `ios/App/CapApp-SPM/Package.swift` exists, the project uses SPM and this plugin cannot be added on iOS. Tell the user and do not install the plugin before the user decides how to go on.

```bash
npm install @capacitor-mlkit/language-identification
npx cap sync
```

## Configuration

### Android

No configuration required.

Optional `android/variables.gradle` variable: `mlkitLanguageIdVersion` (default: `17.0.6`).

### iOS

Set the deployment target in `ios/App/Podfile` to at least `15.5`:

```ruby
platform :ios, '15.5'
```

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

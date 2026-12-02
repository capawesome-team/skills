# MLKit Translation

Unofficial Capacitor plugin for ML Kit Translation. On-device text translation between 59 languages.

**Package:** `@capacitor-mlkit/translation`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/translation/

## Installation

On iOS the plugin supports only CocoaPods, because the ML Kit SDK does not support Swift Package Manager (SPM). Check before the install:

- If `ios/App/Podfile` exists, the project uses CocoaPods. Go on.
- If `ios/App/CapApp-SPM/Package.swift` exists, the project uses SPM and this plugin cannot be added on iOS. Tell the user and do not install the plugin before the user decides how to go on.

```bash
npm install @capacitor-mlkit/translation
npx cap sync
```

## Configuration

### Android

Optional `android/variables.gradle` variable: `mlkitTranslateVersion` (default: `17.0.3`).

### iOS

Set the deployment target in `ios/App/Podfile` to at least `15.5`:

```ruby
platform :ios, '15.5'
```

## Usage

```typescript
import { Translation, Language } from '@capacitor-mlkit/translation';

const { text } = await Translation.translate({
  text: 'Good morning!',
  sourceLanguage: Language.English,
  targetLanguage: Language.German,
});

await Translation.downloadModel({ language: Language.English });
const { languages } = await Translation.getDownloadedModels();
await Translation.deleteDownloadedModel({ language: Language.English });
```

## Notes

- All methods are Android/iOS only.
- Language models are ~30MB each. Download them over WiFi unless the user decides otherwise.
- If a model is not downloaded, `translate()` auto-downloads it (adds latency on first call).
- 59 supported languages including English, Spanish, French, German, Chinese, Japanese, Korean, Arabic, Hindi, and many more.

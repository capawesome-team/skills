# MLKit Entity Extraction

Unofficial Capacitor plugin for ML Kit Entity Extraction. Detects structured data such as addresses, date-times, and phone numbers in raw text on the device.

**Package:** `@capacitor-mlkit/entity-extraction`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/entity-extraction/

## Installation

On iOS the plugin supports only CocoaPods, because the ML Kit SDK does not support Swift Package Manager (SPM). Check before the install:

- If `ios/App/Podfile` exists, the project uses CocoaPods. Go on.
- If `ios/App/CapApp-SPM/Package.swift` exists, the project uses SPM and this plugin cannot be added on iOS. Tell the user and do not install the plugin before the user decides how to go on.

```bash
npm install @capacitor-mlkit/entity-extraction
npx cap sync
```

## Configuration

### Android

No configuration required.

Optional `android/variables.gradle` variable: `mlkitEntityExtractionVersion` (default: `16.0.0-beta6`).

### iOS

Set the deployment target in `ios/App/Podfile` to at least `15.5`:

```ruby
platform :ios, '15.5'
```

## Usage

```typescript
import { EntityExtraction, EntityType, Language } from '@capacitor-mlkit/entity-extraction';

await EntityExtraction.downloadModel({ language: Language.English });

const { annotations } = await EntityExtraction.extractEntities({
  text: "Let's meet tomorrow at 5pm.",
  language: Language.English,
  referenceTime: Date.now(),
  referenceTimeZone: 'America/New_York',
});
for (const annotation of annotations) {
  for (const entity of annotation.entities) {
    if (entity.type === EntityType.DateTime) {
      console.log(annotation.text, entity.timestamp);
    }
  }
}

const { languages } = await EntityExtraction.getDownloadedModels();
await EntityExtraction.deleteDownloadedModel({ language: Language.English });
```

## Notes

- All methods are Android/iOS only.
- The underlying ML Kit Entity Extraction API is in **beta**.
- `referenceTime` and `referenceTimeZone` resolve relative date-times such as "tomorrow".
- A per-language model must be downloaded before extraction. `extractEntities()` throws `ErrorCode.ModelNotDownloaded` if the model is missing.
- Supported entity types include `Address`, `DateTime`, `Email`, `FlightNumber`, `Iban`, `Isbn`, `Money`, `PaymentCard`, `Phone`, `TrackingNumber`, and `Url`.

# MLKit Entity Extraction

Unofficial Capacitor plugin for ML Kit Entity Extraction. Detects structured data such as addresses, date-times, and phone numbers in raw text on the device.

**Package:** `@capacitor-mlkit/entity-extraction`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/entity-extraction.md

## Installation

On iOS, version 9 of the plugin supports CocoaPods and Swift Package Manager (SPM). Version 8 and older support CocoaPods only. In a Capacitor 8 project with SPM, the plugin is left out of the iOS app: tell the user this before the install and ask whether to go on. Check the iOS project before the install:

- `ios/App/Podfile` exists: the project uses CocoaPods. CocoaPods is the supported way to use this plugin on iOS, because Google ships ML Kit only for CocoaPods. Go on.
- `ios/App/CapApp-SPM/Package.swift` exists: the project uses SPM. Support for SPM is experimental. Google ships no Swift packages for ML Kit. With SPM the plugin loads ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of the plugin. Its binaries are rebuilt and changed by a third party and may stop working at any time. Tell the user this and install the plugin only after the user's yes.
- No `ios/` directory exists and the user wants iOS: Capacitor creates new iOS projects with SPM by default. For the supported setup, add the iOS platform with CocoaPods: `npx cap add ios --packagemanager CocoaPods`. Do not do this if `package.json` lists a `@capacitor-firebase/*` plugin in version 9, because such an app must use SPM.

An app that also uses a Capacitor Firebase plugin (`@capacitor-firebase/*`) in version 9 must use SPM, because version 9 of the Capacitor Firebase plugins does not support CocoaPods. Such an app gets ML Kit through the experimental package above. This combination was tested only with `@capacitor-mlkit/barcode-scanning` and Firebase iOS SDK 13.3.0. There the two build and run together without an extra step.

```bash
npm install @capacitor-mlkit/entity-extraction@9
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

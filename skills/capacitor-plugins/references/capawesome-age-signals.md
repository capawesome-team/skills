# Age Signals

Request age signals using the Play Age Signals API (Android) and DeclaredAgeRange (iOS) for age verification and compliance.

**Package:** `@capawesome/capacitor-age-signals`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/age-signals/

## Installation

```bash
npm install @capawesome/capacitor-age-signals
npx cap sync
```

## Configuration

### Android

#### Variables

Optionally define in `android/variables.gradle`:

- `$androidPlayAgeSignalsVersion` version of `com.google.android.play:age-signals` (default: `0.0.6`)

The `FakeAgeSignalsManager` testing API is part of the same library. No extra dependency is needed for testing.

### iOS

#### Entitlements

The app needs the `com.apple.developer.declared-age-range` entitlement. Add the key by the rule in [ios-entitlements.md](ios-entitlements.md). If the rule sends the user to Xcode, the capability to add is the one for the Declared Age Range API:

```xml
<key>com.apple.developer.declared-age-range</key>
<true/>
```

## Usage

### Request the age range

```typescript
import { AgeRangeStatus, AgeSignals } from '@capawesome/capacitor-age-signals';

const { available } = await AgeSignals.isAvailable();

const result = await AgeSignals.requestAgeRange(); // May show a system prompt
if (result.status === AgeRangeStatus.Shared) {
  console.log('Lower Bound:', result.ageRange?.lowerBound);
  console.log('Upper Bound:', result.ageRange?.upperBound);
}
```

### Read the age range without a prompt (Android only)

```typescript
import { AgeSignals } from '@capawesome/capacitor-age-signals';

const result = await AgeSignals.getAgeRange();
console.log('Significant Change:', result.significantChange?.status);
```

### Check the regulatory requirements

```typescript
import { AgeSignals, RegulatoryFeature } from '@capawesome/capacitor-age-signals';

const result = await AgeSignals.getRegulatoryRequirements();
console.log('Age Assurance Required:', result.ageAssuranceRequired);

// iOS only
if (result.regulatoryFeatures.includes(RegulatoryFeature.SignificantAppChangeRequiresAdultNotification)) {
  await AgeSignals.showSignificantUpdateAcknowledgment({
    updateDescription: 'This app now supports direct messages between users.',
  });
}
```

### Testing with the fake manager (Android only)

```typescript
import { AgeRangeSource, AgeRangeStatus, AgeSignals } from '@capawesome/capacitor-age-signals';

// Only works in debuggable builds
await AgeSignals.setUseFakeManager({ useFake: true });

// The user agrees to share their age range
await AgeSignals.setNextAgeSignalsAccessResult({ status: AgeRangeStatus.Shared });

// Set up a supervised user (13-17 years old)
await AgeSignals.setNextAgeSignalsResult({
  ageLower: 13,
  ageUpper: 17,
  ageRangeSource: AgeRangeSource.TierB,
});

// Returns the fake result
const result = await AgeSignals.requestAgeRange();

await AgeSignals.setUseFakeManager({ useFake: false });
```

## Notes

- `AgeRangeStatus` values: `Shared`, `NotShared`, `Unspecified` (Android only), `VerificationRequired` (Android only). On Android, `VerificationRequired` means the user must resolve their status in the Google Play Store first.
- `ageRange` is `undefined` if the status is not `Shared`. `lowerBound` is `undefined` if the user is below the lowest age gate. `upperBound` is `undefined` if the user meets or exceeds the highest age gate.
- On iOS, `requestAgeRange(...)` accepts an `ageGates` option: 1 to 3 ages in ascending order, at least two years apart (default `[13, 15, 18]`).
- `installId` and `significantChange` are Android-only fields. `ageRange.activeParentalControls` and `ageRange.ageRangeDeclaration` are iOS-only. `ageRange.ageRangeSource` is Android-only.
- `getAgeRange()` never shows a prompt. Call it only after `requestAgeRange(...)` returned the status `Shared`.
- `isAvailable()` checks for the Google Play Store on Android and for iOS 26.0 or later on iOS. A result of `true` does not guarantee that an age range can be retrieved.
- `getRegulatoryRequirements()` is available on Android and iOS 26.2+. On Android it needs a newer Play Store app and may reject with `PLAY_STORE_VERSION_OUTDATED` while `requestAgeRange(...)` still works.
- `showSignificantUpdateAcknowledgment(...)` is available on iOS 26.4+ only.
- In release builds, `setUseFakeManager(...)` rejects with `FAKE_MANAGER_NOT_ALLOWED`. More fake manager methods: `setNextAgeSignalsException(...)`, `setNextRequestAgeSignalsAccessException(...)`, `setNextApplicableAgeFeaturesResult(...)`, `setNextApplicableAgeFeaturesException(...)`.

# App Review

Allow users to submit app store reviews and ratings via in-app review dialogs or by opening the app store page.

**Package:** `@capawesome/capacitor-app-review`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/app-review.md

## Installation

```bash
npm install @capawesome/capacitor-app-review@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

No additional configuration is required.

## Usage

### Request an in-app review

```typescript
import { AppReview } from '@capawesome/capacitor-app-review';

await AppReview.requestReview();
```

### Open the app store page

```typescript
import { AppReview } from '@capawesome/capacitor-app-review';

// Android: no options needed (opens the store page of the current app)
await AppReview.openAppStore();

// iOS: the `appId` option is required
await AppReview.openAppStore({ appId: '123456789' });
```

## Notes

- On iOS, `requestReview()` is limited to 3 requests per year by Apple.
- `requestReview()` and `openAppStore()` are only available on Android and iOS.
- `openAppStore()` opens the Play Store on Android and App Store on iOS.
- The `appId` option for `openAppStore()` is iOS-only and required on iOS. It is the Apple ID of the app from the app store URL (e.g. `https://apps.apple.com/app/id123456789`).
- The `androidStorePackageName` option for `openAppStore()` is Android-only. It is the package name of the store app that opens the store entry (e.g. `com.android.vending`). Without it, the system's default handler for `market://` links is used.
- On iOS, `openAppStore()` rejects if the App Store page could not be opened.
- For testing in-app reviews, follow the platform-specific guides:
  - Android: https://developer.android.com/guide/playcore/in-app-review/test
  - iOS: https://developer.apple.com/documentation/storekit/skstorereviewcontroller/3566727-requestreview#4278434

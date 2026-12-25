# Action Sheet

Present a native action sheet with a list of buttons.

**Package:** `@capawesome/capacitor-action-sheet`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/action-sheet.md

## Installation

```bash
npm install @capawesome/capacitor-action-sheet@0.3
npx cap sync
```

This installs version 0.3, the version for Capacitor 9. In a Capacitor 8 project, use `@0.2`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Android

#### Variables

This plugin uses the following project variable (defined in your app's `android/variables.gradle` file):

- `$androidxMaterialVersion` version of `com.google.android.material:material` (default: `1.14.0`)

## Usage

```typescript
import { ActionSheet, ActionSheetButtonStyle, ErrorCode } from '@capawesome/capacitor-action-sheet';

try {
  const { index } = await ActionSheet.showActions({
    title: 'Photo Options',
    message: 'Select an option to perform.',
    options: [
      { title: 'Upload' },
      { title: 'Share' },
      { title: 'Delete', style: ActionSheetButtonStyle.Destructive },
      { title: 'Cancel', style: ActionSheetButtonStyle.Cancel },
    ],
    cancelable: true, // Dismiss by tapping outside or pressing back (Android). Default: true.
  });
  // index: zero-based index of the selected button in the `options` array
} catch (error) {
  if (error.code === ErrorCode.Canceled) {
    // The user selected the Cancel-style button or dismissed the action sheet.
  }
}
```

`ActionSheetButtonStyle` values: `DEFAULT`, `DESTRUCTIVE`, `CANCEL`.

## Notes

- Only available on Android and iOS; there is no Web implementation.
- The `Cancel`-style button should be the last entry in the `options` array.
- On iPad the action sheet is automatically anchored as a popover.
- If the user selects a button with the `ActionSheetButtonStyle.Cancel` style or dismisses the action sheet, the promise is rejected with the `CANCELED` error code.
- `cancelable` only controls the outside-tap/back-button dismissal on Android. On iOS the dismissal is a system behavior. On iPhone, tapping outside dismisses the action sheet only if it has a button with the `Cancel` style. On iPad, tapping outside always dismisses it.
- Largely API-compatible with `@capacitor/action-sheet` (same enum values). The differences are the rejection with `CANCELED` when the user cancels, the `cancelable` option, and rendered `message`/button styles on Android.

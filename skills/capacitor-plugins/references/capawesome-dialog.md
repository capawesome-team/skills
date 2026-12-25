# Dialog

Display native alert, confirm, and prompt dialogs.

**Package:** `@capawesome/capacitor-dialog`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/dialog.md

## Installation

```bash
npm install @capawesome/capacitor-dialog@0.3
npx cap sync
```

This installs version 0.3, the version for Capacitor 9. In a Capacitor 8 project, use `@0.2`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

No additional permissions or configuration are required on any platform.

## Usage

```typescript
import { Dialog } from '@capawesome/capacitor-dialog';

// Alert: single button.
await Dialog.alert({
  title: 'Success',
  message: 'Your changes have been saved.',
  buttonTitle: 'Got it', // Default: 'OK'.
});

// Confirm: OK / Cancel.
const { value } = await Dialog.confirm({
  title: 'Confirm',
  message: 'Do you want to delete this item?',
  okButtonTitle: 'Yes', // Default: 'OK'.
  cancelButtonTitle: 'No', // Default: 'Cancel'.
});
// value: true if confirmed
```

```typescript
import { Dialog, ErrorCode } from '@capawesome/capacitor-dialog';

// Prompt: text input with confirm and cancel.
try {
  const { value } = await Dialog.prompt({
    title: 'Name',
    message: 'What is your name?',
    inputPlaceholder: 'Enter your name',
    inputText: 'John Doe', // Initial value.
  });
  // value: the entered text
} catch (error) {
  if (error.code === ErrorCode.Canceled) {
    // The user canceled the dialog.
  }
}
```

## Notes

- If the user cancels the `prompt(...)` dialog, the promise is rejected with the `CANCELED` error code.
- On Web, dialogs use the browser's built-in `alert`/`confirm`/`prompt`; titles, button titles, and the input placeholder cannot be customized and are ignored.
- `message` is required for all three methods.

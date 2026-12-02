# Dialog

Triggers native dialog windows for alerts, confirmations, and prompts.

**Package:** `@capacitor/dialog`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/dialog

## Installation

```bash
npm install @capacitor/dialog@8
npx cap sync
```

This installs version 8, the version for Capacitor 8. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@7` for Capacitor 7 and `@6` for Capacitor 6. Without a version, npm installs version 9, which fails in a Capacitor 8 project.

## Usage

```typescript
import { Dialog } from '@capacitor/dialog';

await Dialog.alert({ title: 'Error', message: 'Something went wrong' });

const { value } = await Dialog.confirm({ title: 'Confirm', message: 'Are you sure?' });

const { value: name, cancelled } = await Dialog.prompt({
  title: 'Name',
  message: 'Enter your name',
  inputPlaceholder: 'John Doe',
});
```

## Notes

- `alert()` takes `buttonTitle` (default `"OK"`).
- `confirm()` and `prompt()` take `okButtonTitle` (default `"OK"`) and `cancelButtonTitle` (default `"Cancel"`).
- `confirm()` returns `value: true` if the positive button was clicked.
- `prompt()` also takes `inputText` for prepopulated text.

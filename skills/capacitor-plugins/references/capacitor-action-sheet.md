# Action Sheet

Provides access to native Action Sheets.

**Package:** `@capacitor/action-sheet`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/action-sheet

## Installation

```bash
npm install @capacitor/action-sheet@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

## Configuration

### Android

Optional. To change the version of `com.google.android.material:material`, set `androidxMaterialVersion` in `android/variables.gradle`. In version 9 the default is `1.14.0`. In version 8 it is `1.13.0`.

### Web

Requires PWA Elements. Install the package:

```bash
npm install @ionic/pwa-elements
```

Register the elements in the entry file of the app (for example `src/main.ts` or `src/main.tsx`), before the app is rendered:

```typescript
import { defineCustomElements } from '@ionic/pwa-elements/loader';

defineCustomElements(window);
```

## Usage

```typescript
import { ActionSheet, ActionSheetButtonStyle } from '@capacitor/action-sheet';

const result = await ActionSheet.showActions({
  title: 'Photo Options',
  message: 'Select an option to perform',
  options: [
    { title: 'Upload' },
    { title: 'Share' },
    { title: 'Remove', style: ActionSheetButtonStyle.Destructive },
  ],
});
console.log('Action index:', result.index);
```

## Notes

- `ActionSheetButtonStyle` (Default, Destructive, Cancel) is iOS-only.
- `message` property is iOS-only.
- `icon` property is Web-only (Ionicons).
- `result.index` is zero-based. It is `-1` if the Action Sheet was canceled.
- `cancelable` option and `result.canceled` exist since 8.1.0. On Web they need `@ionic/pwa-elements` 3.4.0 or higher.
- On iOS 26+ the `Cancel` button is not displayed. The Action Sheet is canceled by a tap outside.

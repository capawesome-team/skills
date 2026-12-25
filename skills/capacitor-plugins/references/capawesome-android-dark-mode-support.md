# Android Dark Mode Support

Enable correct behavior of the `prefers-color-scheme` CSS media feature on Android.

**Package:** `@capawesome/capacitor-android-dark-mode-support`
**Platforms:** Android
**Documentation:** https://capawesome.io/docs/sdks/capacitor/android-dark-mode-support.md

## Installation

```bash
npm install @capawesome/capacitor-android-dark-mode-support@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

### Android

#### Variables

Optionally define in `android/variables.gradle`:

- `$androidxWebkitVersion` version of `androidx.webkit:webkit` (default: `1.17.1`)

## Usage

The plugin only needs to be installed. No code changes are required.

Once installed, the [`prefers-color-scheme`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme) CSS media feature will work correctly on Android, enabling seamless dark mode support.

## Notes

- This is a zero-configuration plugin. Just install it and it works.
- No API methods are exposed. The plugin automatically patches the WebView behavior.
- Only affects Android. On iOS and Web, `prefers-color-scheme` already works natively.

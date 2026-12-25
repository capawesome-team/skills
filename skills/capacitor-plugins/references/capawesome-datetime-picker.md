# Datetime Picker

Capacitor plugin for date and time selection with localization, theming, and min/max constraints.

**Package:** `@capawesome-team/capacitor-datetime-picker`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/datetime-picker.md

## Installation

```bash
npm install @capawesome-team/capacitor-datetime-picker@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

No platform-specific configuration required.

## Usage

```typescript
import { DatetimePicker } from '@capawesome-team/capacitor-datetime-picker';

const present = async () => {
  const date = new Date('1995-12-24T02:23:00');

  const { value } = await DatetimePicker.present({
    cancelButtonText: 'Cancel',
    doneButtonText: 'Ok',
    mode: 'time',
    value: date.toISOString(),
    theme: 'dark',
    locale: 'en-US',
  });

  return value;
};

const cancel = async () => {
  await DatetimePicker.cancel();
};
```

## Key Options

- `mode`: `'date'`, `'time'`, `'datetime'`, or `'month'` (default: `'datetime'`). The `month` mode lets the user pick a month and year only. The returned value is the first day of the selected month at 00:00:00 local time.
- `format`: Format string for input/output values (default: `"yyyy-MM-dd'T'HH:mm:ss.sss'Z'"`).
- `locale`: BCP 47 language tag for UI language.
- `theme`: `'auto'`, `'light'`, or `'dark'`.
- `min` / `max`: Earliest/latest selectable date/time (must match `format`).
- `value`: Predefined value when opening the picker (must match `format`).
- `androidDatePickerMode`: `'spinner'` or `'calendar'` (Android only).
- `androidTimePickerMode`: `'clock'` or `'spinner'` (Android only).
- `minuteInterval`: Minute granularity for time picker (iOS only, must divide evenly into 60).

## Notes

- An error is thrown if the user cancels or dismisses the picker.
- The `cancel()` method can programmatically dismiss the active picker.
- The returned `value` format matches the `format` parameter.

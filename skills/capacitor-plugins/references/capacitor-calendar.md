# Calendar

Create, find, modify and remove events in the device calendar.

**Package:** `@capacitor/calendar`

**Platforms:** Android, iOS (no Web)
**Documentation:** https://capacitorjs.com/docs/apis/calendar

## Installation

```bash
npm install @capacitor/calendar@2
npx cap sync
```

This installs version 2, the version for Capacitor 9. The plugin has its own version numbers. Read the Capacitor major of the project from `@capacitor/core` in `package.json` and install the package of this table:

| Capacitor | Install |
| --- | --- |
| 9 | `@capacitor/calendar@2` |
| 8 | `@capacitor/calendar@1` |

The plugin has no version for Capacitor 7 or 6.

## Configuration

### iOS

Add to `ios/App/App/Info.plist`. Without these keys iOS crashes on the first calendar access. iOS 17 has two access levels with one key each. The third key is for older iOS versions:

```xml
<key>NSCalendarsFullAccessUsageDescription</key>
<string>We need access to your calendar to search, create and remove events.</string>
<key>NSCalendarsWriteOnlyAccessUsageDescription</key>
<string>We need access to your calendar to create events.</string>
<key>NSCalendarsUsageDescription</key>
<string>We need access to your calendar to search, create and remove events.</string>
```

### Android

No change is needed. The plugin declares `READ_CALENDAR` and `WRITE_CALENDAR` in its own manifest, and the manifest merge adds them to the app.

## Usage

```typescript
import { Calendar } from '@capacitor/calendar';

const status = await Calendar.checkPermissions();
if (status.writeCalendar !== 'granted') {
  await Calendar.requestPermissions({ permissions: ['writeCalendar'] });
}

const start = Date.now() + 60 * 60 * 1000;
const { id } = await Calendar.createEvent({
  title: 'Team meeting',
  location: 'Office',
  notes: 'Bring the report.',
  startDate: start,
  endDate: start + 60 * 60 * 1000,
  firstReminderMinutes: 15,
});

const { events } = await Calendar.findEvents({ title: 'Team meeting' });

await Calendar.modifyEvent({
  filter: { title: 'Team meeting' },
  newEvent: { location: 'Room 2' },
});

await Calendar.deleteEvent({ id });

const { calendars } = await Calendar.listCalendars();
await Calendar.openCalendar({ date: start });
```

## Notes

- All dates are epoch milliseconds. iOS stores dates with a precision of one second, so `startDate` and `endDate` come back without milliseconds.
- The permissions are `readCalendar` and `writeCalendar`. `requestPermissions()` without options requests both.
- On iOS 17 and later, `readCalendar` means full access. A request for only `writeCalendar` asks for write-only access ("Add Events Only").
- On Android, each method also requests the runtime permission that it needs: read for `findEvents()` and `listCalendars()`, write for `createEvent()` and `createCalendar()`, both for `modifyEvent()`, `deleteEvent()` and `deleteCalendar()`.
- `createEventInteractively()` takes the same options as `createEvent()` and opens the system event editor with these values. On iOS 17 and later it needs no calendar permission. On iOS it resolves with the `id` when the user saves, and fails with `OS-PLUG-CLDR-0006` when the user cancels. On Android it resolves with an empty result when the editor closes.
- `CreateEventOptions` takes `title`, `location`, `notes`, `startDate`, `endDate`, `isAllDay`, `calendarId`, `calendarName`, `url`, `firstReminderMinutes`, `secondReminderMinutes` and `recurrence`. Android ignores `url`.
- `recurrence` takes `frequency` (`'daily'`, `'weekly'`, `'monthly'` or `'yearly'`), `interval` (default `1`) and either `endDate` or `count`.
- `findEvents()` matches `title`, `location` and `notes` as substrings, without regard to case. Without `startDate` and `endDate` it searches from six months ago to two years ahead. A recurring event is returned once per occurrence.
- `modifyEvent()` changes the first event that matches `filter`, and only the fields in `newEvent`. It fails with `OS-PLUG-CLDR-0001` when no event matches.
- `deleteEvent()` deletes by `id`. Without `id` it deletes every event that matches the filter fields. Deleting a recurring event removes the whole series. With `id` and `fromDate`, the occurrences before that date stay.
- Calendars: `listCalendars()`, `createCalendar({ name, color })` with `color` as `#RRGGBB`, and `deleteCalendar({ name })`.
- `openCalendar()` opens the system calendar app, at `date` or today. It needs no permission.
- Error codes: `OS-PLUG-CLDR-0000` unknown error, `0001` invalid argument, `0003` pending operation, `0004` I/O error, `0005` not supported, `0006` cancelled, `0020` permission denied.
- No Web support.

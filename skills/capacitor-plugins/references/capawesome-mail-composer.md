# Mail Composer

Open the native email composer prefilled with recipients, subject, body, and attachments.

**Package:** `@capawesome/capacitor-mail-composer`
**Platforms:** Android, iOS, Web (Web via `mailto:`, without attachments)
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mail-composer.md

## Installation

```bash
npm install @capawesome/capacitor-mail-composer@0.3
npx cap sync
```

This installs version 0.3, the version for Capacitor 9. In a Capacitor 8 project, use `@0.2`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Android

#### Attachments

To attach files, the plugin uses the `FileProvider` that Capacitor already registers for your app (authority `${applicationId}.fileprovider`). Ensure the directories your attachments are stored in are covered by the `android/app/src/main/res/xml/file_paths.xml` resource of your app. Otherwise, `composeMail(...)` rejects with an error.

Attachments passed as base64 strings (`data` and `name`) are written to the cache directory of the app. The default `file_paths.xml` of a Capacitor app already covers it with a `cache-path` entry.

## Usage

```typescript
import { MailComposer } from '@capawesome/capacitor-mail-composer';

// Check whether the device can compose emails.
const { canCompose } = await MailComposer.canComposeMail();

// Open the composer. The user decides whether to send; the plugin never sends.
const { status } = await MailComposer.composeMail({
  to: ['jane@example.com'],
  cc: ['john@example.com'],
  bcc: ['secret@example.com'],
  subject: 'Hello World',
  body: 'This is the body of the email.',
  // Not supported on Web. Each attachment is an object.
  attachments: [
    { path: '/path/to/file.pdf' }, // Absolute path or file:// URI.
    { data: 'SGVsbG8gV29ybGQ=', name: 'log.txt' }, // Base64 content and file name.
  ],
});
// status: 'sent' | 'saved' | 'canceled' | 'unknown'
```

## Notes

- The plugin never sends the email itself; the user reviews it and decides whether to send.
- `canComposeMail()`: on iOS returns `true` only if a mail account is configured; on Android `true` if a mail app is installed; on Web always `true` (best effort, not verifiable).
- `status`: on Android always `'unknown'` (the mail intent returns no reliable result); on iOS the real status is returned; on Web always `'unknown'`.
- On iOS, `composeMail(...)` rejects as unavailable if no mail account is configured. Use `canComposeMail()` to check upfront.
- Web limitations (`mailto:`): attachments are not supported and cause `composeMail(...)` to reject; HTML bodies (`isHtml`) are not supported and the body is always plain text; long bodies may be truncated due to URL length limits.
- On Android, `isHtml` is best-effort because many mail apps ignore HTML.
- An attachment needs either `path` or `data`. With `data`, `name` is required. If both are set, `path` is used. Prefer `path` for large files, because `data` loads the whole file into memory.
- `ErrorCode` values: `ATTACHMENT_NOT_FOUND`, `COMPOSE_FAILED`.

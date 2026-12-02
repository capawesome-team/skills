# Screenshot

Capacitor plugin for taking screenshots. Returns a file path (Android/iOS) or data URI (Web).

**Package:** `@capawesome/capacitor-screenshot`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/screenshot/

## Installation

```bash
npm install @capawesome/capacitor-screenshot html2canvas@1
npx cap sync
```

The `html2canvas` package is used by the Web implementation. Keep its version. The plugin only accepts version 1 (`^1.4.1`).

## Usage

### Take a screenshot

```typescript
import { Screenshot } from '@capawesome/capacitor-screenshot';

const { uri } = await Screenshot.take();
console.log('Screenshot saved at:', uri);
```

## Notes

- On Android and iOS, `uri` is a file path to the saved screenshot.
- On Web, `uri` is a data URI string.
- Web support requires the `html2canvas` package from the install command above.
- No platform-specific configuration is required.

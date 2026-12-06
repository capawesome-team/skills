# Http

Native HTTP support by patching `fetch` and `XMLHttpRequest` to use native libraries.

**Package:** `@capacitor/core` (bundled)

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/http

## Installation

Bundled with `@capacitor/core`. No separate install needed.

## Configuration

The patching of `window.fetch` and `XMLHttpRequest` is disabled by default. Enable it in `capacitor.config.json` (or `capacitor.config.ts`):

```json
{
  "plugins": {
    "CapacitorHttp": {
      "enabled": true
    }
  }
}
```

- `enabled` (boolean, default `false`): Patch `fetch` and `XMLHttpRequest` to use native libraries.
- `disabled` (boolean, default `false`): Only with Capacitor 9.1.0 or newer. `true` stops the plugin from loading on iOS and Android. Its methods then fail as unimplemented, and `fetch` and `XMLHttpRequest` are not patched, even with `enabled: true`.

The helper methods below work without `enabled`.

## Usage

```typescript
import { CapacitorHttp, HttpResponse } from '@capacitor/core';

const response: HttpResponse = await CapacitorHttp.get({
  url: 'https://api.example.com/data',
  headers: { Authorization: 'Bearer token' },
  params: { size: 'XL' },
});
console.log(response.status, response.data);

const postResponse = await CapacitorHttp.post({
  url: 'https://api.example.com/data',
  headers: { 'Content-Type': 'application/json' },
  data: { key: 'value' },
});
```

## Notes

- Methods: `request()`, `get()`, `post()`, `put()`, `patch()`, `delete()`. `request()` takes the `method` as an option.
- Data can only be string or JSON on Android/iOS. For large files use `@capacitor/file-transfer` (see [capacitor-file-transfer.md](capacitor-file-transfer.md)).
- Other options: `params`, `readTimeout`, `connectTimeout`, `responseType`, `webFetchExtra` (Web).

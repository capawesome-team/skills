# Plugin Configuration

> **Capacitor vs Cordova:** The options below apply to both frameworks. In **Capacitor**, they are set under `plugins.LiveUpdate` in `capacitor.config.ts`/`capacitor.config.json`. In **Cordova**, they are set as `<preference>` elements in `config.xml` (see the [Cordova Preference Mapping](#cordova-preference-mapping) below).

> **"Since" versions:** The "Since" column shows when an option was introduced on the main line of the plugin. It does not say what a Capacitor 6 or 7 release holds. The `v6-lts` and `v7-lts` releases can lack features of the newer lines, for example Electron support. On Capacitor 6 or 7, check the README of the installed version (`node_modules/@capawesome/capacitor-live-update/README.md`) before using an option whose "Since" version is higher than the installed version, for example an option marked 8.x. Always install the latest release of the app's dist-tag.

## Capacitor

All options are set under `plugins.LiveUpdate` in `capacitor.config.ts` or `capacitor.config.json`.

| Option                         | Type                          | Default                        | Since | Description                                                                                                                                                                                                          |
| ------------------------------ | ----------------------------- | ------------------------------ | ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `appId`                        | `string`                      | —                              | 5.0.0 | The Capawesome Cloud app ID (UUID). Not the native app identifier.                                                                                                                                                   |
| `autoBlockRolledBackBundles`   | `boolean`                     | `false`                        | 7.3.0 | Automatically block bundles that caused a rollback (up to 100). When the limit is reached, the oldest blocked bundle is unblocked. No effect if `readyTimeout` is `0`. Android, iOS and Electron.                   |
| `autoDeleteBundles`            | `boolean`                     | `false`                        | 5.0.0 | Automatically delete unused bundles after `ready()` is called.                                                                                                                                                       |
| `autoUpdateStrategy`           | `'none'` \| `'background'`   | `'none'`                       | 7.3.0 | `none`: No automatic updates. `background`: Download in the background at app start and on resume (if the last check was more than 15 minutes ago). The update is applied at the next app start. Android, iOS and Electron. |
| `defaultChannel`               | `string`                      | —                              | 6.3.0 | Default channel. Can be overridden by `setChannel()`, `sync()` channel param, or native config. Without it and without a native channel, the device uses the default channel of the app in Capawesome Cloud.       |
| `httpTimeout`                  | `number`                      | `60000`                        | 6.4.0 | Timeout in milliseconds for HTTP requests.                                                                                                                                                                           |
| `publicKey`                    | `string`                      | —                              | 6.1.0 | PEM-encoded RSA public key for bundle integrity verification.                                                                                                                                                        |
| `readyTimeout`                 | `number`                      | `0`                            | 5.0.0 | Timeout in ms to wait for `ready()` before rolling back. Set to e.g. `10000` for rollback protection. `0` disables.                                                                                                 |
| `serverDomain`                 | `string`                      | `'api.cloud.capawesome.io'`    | 7.0.0 | API domain without scheme or path. Only needed with a self-hosted reverse proxy.                                                                                                                                   |

## Example Configuration

```typescript
import { CapacitorConfig } from "@capacitor/cli";

const config: CapacitorConfig = {
  plugins: {
    LiveUpdate: {
      appId: "6e351b4f-69a7-415e-a057-4567df7ffe94",
      autoUpdateStrategy: "background",
      readyTimeout: 10000,
      autoDeleteBundles: true,
      autoBlockRolledBackBundles: true,
      defaultChannel: "production",
    },
  },
};

export default config;
```

## Cordova Preference Mapping

In Cordova, each option is configured as a `<preference>` in `config.xml`. The plugin reads these preferences **only when a platform is added** — after changing a preference, run `cordova platform rm <platform>` and `cordova platform add <platform>` to apply it.

| Capacitor option             | Cordova preference                | Default                     |
| ---------------------------- | --------------------------------- | --------------------------- |
| `appId`                      | `APP_ID`                          | —                           |
| `autoBlockRolledBackBundles` | `AUTO_BLOCK_ROLLED_BACK_BUNDLES`  | `false`                     |
| `autoDeleteBundles`          | `AUTO_DELETE_BUNDLES`             | `false`                     |
| `autoUpdateStrategy`         | `AUTO_UPDATE_STRATEGY`            | `none`                      |
| `defaultChannel`             | `DEFAULT_CHANNEL`                 | —                           |
| `httpTimeout`                | `HTTP_TIMEOUT`                    | `60000`                     |
| `publicKey`                  | `PUBLIC_KEY`                      | —                           |
| `readyTimeout`               | `READY_TIMEOUT`                   | `0`                         |
| `serverDomain`               | `SERVER_DOMAIN`                   | `api.cloud.capawesome.io`   |

Example `config.xml`:

```xml
<preference name="APP_ID" value="6e351b4f-69a7-415e-a057-4567df7ffe94" />
<preference name="AUTO_UPDATE_STRATEGY" value="background" />
<preference name="READY_TIMEOUT" value="10000" />
<preference name="AUTO_BLOCK_ROLLED_BACK_BUNDLES" value="true" />
<preference name="DEFAULT_CHANNEL" value="production" />
```

Preferences can also be passed as plugin variables at install time, e.g. `cordova plugin add @capawesome/cordova-live-update --variable APP_ID=<APP_ID>`.

## Channel Priority

The channel is resolved in the following order (highest priority first):

1. **Forced channel** (set via Capawesome Cloud Console or CLI per device — highest priority)
2. **`sync()` channel parameter** (not persisted, single-call override)
3. **`setChannel()`** (persisted in SharedPreferences/UserDefaults)
4. **Native config** (`CapawesomeLiveUpdateDefaultChannel` in `Info.plist` on iOS, `capawesome_live_update_default_channel` in `strings.xml` on Android, `plugins.LiveUpdate.defaultChannel` in `electron/capacitor.electron.config.ts` on Electron)
5. **Capacitor config** `defaultChannel` (Cordova: the `DEFAULT_CHANNEL` preference)

If none of them is set, the device asks for no channel and Capawesome Cloud uses the default channel of the app. A new app has the default channel `default`. Change it with `npx @capawesome/cli apps:update --app-id <APP_ID> --channel <CHANNEL_NAME>`.

## Notes

- `publicKey` / `PUBLIC_KEY` must not contain line breaks. The value is printed in the right form when the key pair is created. See "Code Signing" in `live-update-advanced-topics.md`. Never run `apps:liveupdates:generatesigningkey` only to print the value. The command creates a new key pair and replaces existing key files without a question. For an existing `public.pem`, use its content with the line breaks removed.
- After a change of the Capacitor config run `npx cap sync`. The change reaches users only with a new native build.

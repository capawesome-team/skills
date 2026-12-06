# Storage Solutions

Choose the right storage solution for a Capacitor app based on data size, complexity, and security requirements.

## Storage Options

### 1. Capacitor Preferences API (Small Key-Value Data)

**Best for**: User settings, feature flags, simple app state.

The `@capacitor/preferences` plugin provides a native key-value store that persists across app restarts and is not subject to OS eviction (unlike `localStorage`).

```bash
npm install @capacitor/preferences@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

```typescript
import { Preferences } from '@capacitor/preferences';

// Store
await Preferences.set({ key: 'user_id', value: '12345' });

// Retrieve
const { value } = await Preferences.get({ key: 'user_id' });

// Remove
await Preferences.remove({ key: 'user_id' });

// Clear all
await Preferences.clear();
```

**Limitations**: Values must be strings. Store objects with `JSON.stringify(...)`. Not suitable for large datasets or complex queries. The data is not encrypted, so do not store tokens or credentials in it.

For full plugin setup, use the `capacitor-plugins` skill.

### 2. SQLite (Large Data, Complex Queries)

**Best for**: Relational data, offline-first apps, large datasets, apps requiring complex queries.

Options:
- `@capawesome-team/capacitor-sqlite` — Capawesome SQLite plugin for Android, iOS, Web and Electron. It is a Premium SDK and needs a [Capawesome Cloud](https://capawesome.io/pricing/) plan.
- `@capacitor-community/sqlite` — Community-maintained SQLite plugin.

For plugin installation and configuration, use the `capacitor-plugins` skill. Its step "Set Up Access to a Premium SDK" (Step 4 of its `SKILL.md`, described in its `references/premium-sdk-setup.md`) covers the access to Premium SDKs.

### 3. Secure Storage (Sensitive Data)

**Best for**: Authentication tokens, encryption keys, credentials.

Options:
- `@capawesome-team/capacitor-secure-preferences` — Encrypted key-value storage using the Keychain (iOS) and the Keystore (Android). It also supports the Web. It is a Premium SDK and needs a [Capawesome Cloud](https://capawesome.io/pricing/) plan.

For plugin installation and configuration, use the `capacitor-plugins` skill.

### 4. Filesystem (Files, Binary Data)

**Best for**: Documents, images, downloads, cached files.

The `@capacitor/filesystem` plugin provides file read/write access.

For plugin installation and configuration, use the `capacitor-plugins` skill. See also `references/file-handling.md` for file handling best practices.

## What NOT to Use

### `localStorage`

- **Problem**: It must be considered transient. The OS reclaims `localStorage` from WebViews when a device is running low on space.
- **Use instead**: `@capacitor/preferences` for the same key-value pattern with native persistence.

### `IndexedDB`

- **Problem**: Also subject to OS eviction on iOS. On Android, the persisted storage API can mark IndexedDB as persisted.
- **Use instead**: SQLite for structured data that must persist reliably.

### Cookies

- **Problem**: Cookies in a WebView have limited storage, expiration constraints, and inconsistent behavior across platforms.
- **Use instead**: `@capacitor/preferences` or a secure storage plugin.

Changing `server.androidScheme`, `server.iosScheme` or `server.hostname` in the Capacitor configuration changes the origin of the app. Data in `localStorage`, IndexedDB and cookies is then no longer accessible.

## Decision Guide

| Requirement | Recommended Solution |
| ----------- | -------------------- |
| App settings, user preferences | `@capacitor/preferences` |
| Authentication tokens, sensitive keys | `@capawesome-team/capacitor-secure-preferences` (Premium SDK) |
| Relational data, offline-first | SQLite (`@capawesome-team/capacitor-sqlite`, a Premium SDK, or `@capacitor-community/sqlite`) |
| Files, images, documents | `@capacitor/filesystem` |
| Large binary blobs | `@capacitor/filesystem` (write to disk, reference by path) |

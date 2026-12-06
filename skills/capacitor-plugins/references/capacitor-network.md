# Network

Network and connectivity information.

**Package:** `@capacitor/network`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/network

## Installation

```bash
npm install @capacitor/network@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

## Usage

```typescript
import { Network } from '@capacitor/network';

const status = await Network.getStatus();
console.log('Connected:', status.connected, 'Type:', status.connectionType);

Network.addListener('networkStatusChange', (status) => {
  console.log('Network changed:', status.connectionType);
});
```

## Notes

- `connectionType`: `'wifi' | 'cellular' | 'none' | 'unknown'`.

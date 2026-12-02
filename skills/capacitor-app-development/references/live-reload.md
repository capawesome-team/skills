# Live Reload

Set up live reload to instantly see web code changes on a native device or emulator without rebuilding the native binary.

## Overview

Live reload connects the native app's WebView to a development server running on the developer's machine instead of loading bundled web assets from the device filesystem. When web code changes, the dev server triggers a reload in the WebView.

## Prerequisites

- The development machine and the target device must be on the **same Wi-Fi network** (for physical devices).
- The development server must bind to `0.0.0.0` to accept connections from the device.

## Option A: `npx cap run --live-reload` (Recommended)

The Capacitor CLI sets the live reload URL for the run. It overrides `server.url` of the configuration, so the configuration file stays untouched.

The CLI does **not** start the dev server. Start it first, bound to `0.0.0.0` (see Option C, Step 2), and keep it running. Then run the app with the port of the dev server:

```bash
npx cap run android --live-reload --port 5173 --target <DEVICE_ID>
npx cap run ios --live-reload --port 5173 --target <DEVICE_ID>
```

Replace `5173` with the port of the dev server. Get the device ID from `npx cap run android --list` or `npx cap run ios --list`.

Options:
- `--live-reload` or `-l`: Set the live reload URL via the CLI.
- `--port <port>`: Port of the live reload URL.
- `--host <host>`: Host of the live reload URL. Use the LAN IP address of the development machine for a physical device.
- `--https`: Use `https://` instead of `http://` for the live reload URL.
- `--forwardPorts <port1:port2>`: Run `adb reverse` for Android. Useful with a USB connection, because the device then reaches the dev server through `localhost`.

## Option B: Ionic CLI

If the project uses the Ionic CLI, it automates all steps, including the dev server. It needs `native-run`:

```bash
npm install -g @ionic/cli native-run
```

Ask the user before installing global packages. Then run:

```bash
ionic cap run android -l --external
ionic cap run ios -l --external
```

The `--external` flag binds the dev server to all network interfaces. The `server` entry that the command creates in the Capacitor configuration is removed after the command terminates.

## Option C: Manual Configuration

For cases where the CLI options do not work, configure live reload manually.

### Step 1: Find the Development Machine's LAN IP Address

**macOS**:

```bash
ifconfig en0 | grep 'inet '
```

**Windows**:

```bash
ipconfig
```

Look for the `IPv4 Address` on the active network adapter.

### Step 2: Start the Dev Server

Start the framework's dev server bound to `0.0.0.0`:

```bash
# Vite
npx vite --host 0.0.0.0

# Angular
npx ng serve --host 0.0.0.0

# React (react-scripts)
HOST=0.0.0.0 npm run start

# Vue CLI
npx vue-cli-service serve --host 0.0.0.0
```

### Step 3: Update Capacitor Config

Add the server URL to `capacitor.config.ts`:

```typescript
const config: CapacitorConfig = {
  server: {
    url: 'http://<LAN_IP>:<PORT>',
    cleartext: true,
  },
};
```

Replace `<LAN_IP>` with the IP from Step 1 and `<PORT>` with the dev server port.

### Step 4: Copy and Run

`npx cap copy` copies the updated Capacitor configuration into the native projects:

```bash
npx cap copy
npx cap run android --target <DEVICE_ID>
# or
npx cap run ios --target <DEVICE_ID>
```

### Step 5: Clean Up

**Remove the `server` block from `capacitor.config.ts` before building a production release**, then run `npx cap copy` again. Do not commit the server URL to version control.

## Desktop Platforms

On the Electron and Tauri platforms, set `server.url` to the local dev server (for example `http://localhost:5173`) and run the platform with its full package name. See the `capacitor-platforms` skill.

## Troubleshooting

- **Device cannot reach the dev server**: Verify both are on the same network. Check if a firewall is blocking the port. Open the dev server URL in the browser of the device.
- **Android emulator cannot connect**: The emulator has its own network. Use `10.0.2.2` to reach the host machine from the emulator, or use `--forwardPorts` with `npx cap run`.
- **iOS simulator works but physical device does not**: The simulator shares the host network. Physical devices need the LAN IP. Verify the device is on the same Wi-Fi.
- **Blank screen with an HTTP dev server on Android**: Cleartext traffic is disabled by default as of API 28. Set `server.cleartext: true` together with `server.url`.
- **Changes not reflecting**: Verify the dev server is running and the URL in `capacitor.config.ts` is correct. Check the WebView's network requests in the browser developer tools.

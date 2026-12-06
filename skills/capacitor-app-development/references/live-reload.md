# Live Reload

Set up live reload to instantly see web code changes on a native device or emulator without rebuilding the native binary.

## Overview

Live reload connects the native app's WebView to a development server running on the developer's machine instead of loading bundled web assets from the device filesystem. When web code changes, the dev server triggers a reload in the WebView.

## Prerequisites

- The development machine and the target device must be on the **same Wi-Fi network** (for physical devices).
- The development server must bind to `0.0.0.0` to accept connections from the device.

## Option A: `npx cap run` With a Live Reload URL (Recommended)

The Capacitor CLI sets the live reload URL for the run. It overrides `server.url` of the configuration, so the configuration file stays untouched.

The CLI does **not** start the dev server. Start it first, bound to `0.0.0.0` (see Option C, Step 2), and keep it running. Get the device ID from `npx cap run android --list` or `npx cap run ios --list`.

The options differ between the Capacitor versions. Read the major version of `@capacitor/cli` in `package.json` and use the matching command. The options of one version fail in the other.

### Capacitor 9

In a Capacitor 9 project, pass the full URL of the dev server with `--url`:

```bash
npx cap run android --url http://<LAN_IP>:5173 --target <DEVICE_ID>
npx cap run ios --url http://<LAN_IP>:5173 --target <DEVICE_ID>
```

Replace `<LAN_IP>` with the LAN IP address of the development machine (see Option C, Step 1) and `5173` with the port of the dev server. This is the network URL that the dev server prints at its start.

- `--url <url>`: The URL the WebView loads. It must start with `http://` or `https://`.
- `--forwardPorts <port1:port2>`: Run `adb reverse` for Android. Useful with a USB connection, because the device then reaches the dev server through `localhost`.

Capacitor 9 removed the options `--live-reload`, `-l`, `--host`, `--port` and `--https`. Replace them in npm scripts and CI files too:

```diff
-npx cap run android -l --host 192.168.1.68 --port 5173
+npx cap run android --url http://192.168.1.68:5173
```

On a device or emulator with Android 17, see "Android 17" below.

### Capacitor 8 and Older

In a Capacitor 6, 7 or 8 project, use `--live-reload` with the port of the dev server:

```bash
npx cap run android --live-reload --port 5173 --target <DEVICE_ID>
npx cap run ios --live-reload --port 5173 --target <DEVICE_ID>
```

Replace `5173` with the port of the dev server.

- `--live-reload` or `-l`: Set the live reload URL via the CLI.
- `--port <port>`: Port of the live reload URL.
- `--host <host>`: Host of the live reload URL. Use the LAN IP address of the development machine for a physical device.
- `--https`: Use `https://` instead of `http://` for the live reload URL. Capacitor 7 and 8 only.
- `--forwardPorts <port1:port2>`: Run `adb reverse` for Android. Useful with a USB connection, because the device then reaches the dev server through `localhost`.

These versions have no `--url` option.

### The Command Keeps Running

In all versions, the command does not exit after the app has started. It prints `Press Ctrl+C to quit.` and waits, so it blocks the shell.

- **Start**: Start it as a background process. Never run it as a foreground command of an agent, because it does not return.
- **What it changes**: The CLI writes the live reload URL as `server.url` into the copied configuration file of the native project. This is `android/app/src/main/assets/capacitor.config.json` on Android and `ios/App/App/capacitor.config.json` on iOS.
- **Stop**: Stop it with Ctrl+C (the `SIGINT` signal) after the line `Press Ctrl+C to quit.` was printed. Only then does the CLI write the copied configuration file back.
- **After a kill**: If the process was ended in any other way, `server.url` stays in that file. This is the case after a plain `kill`, after a closed terminal and after a stop before the line was printed. The next build of the native project then still loads the app from the dev server. Run `npx cap sync <platform>` or `npx cap copy <platform>`. Both write the file again from the Capacitor configuration of the project.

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

`-l` and `--external` are options of the Ionic CLI. Capacitor 9 only changed the options of `npx cap run`, so this command stays as it is. In a Capacitor 9 project on Android 17, the page does not load until the app has the local network permission. See "Android 17" below.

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

In a Capacitor 9 project on Android 17, the page does not load until the app has the local network permission. See "Android 17" below.

### Step 5: Clean Up

**Remove the `server` block from `capacitor.config.ts` before building a production release**, then run `npx cap copy` again. Do not commit the server URL to version control.

## Android 17

This section applies when all three points are true:

1. The project is on Capacitor 9. A Capacitor 9 app targets API 37. The sign is `compileSdkVersion = 37` in `android/variables.gradle`. The Android Gradle Plugin 9 takes the target API from this value when `android/app/build.gradle` sets no `targetSdkVersion`.
2. The device or emulator runs Android 17 or later.
3. The live reload URL is an address on the local network, such as the LAN IP address of the development machine.

The app then needs the permission `ACCESS_LOCAL_NETWORK` to load the page. Without it, the WebView shows `net::ERR_LOCAL_NETWORK_PERMISSION_MISSING`. Android shows no permission dialog, because the page that would ask for the permission is the page that fails to load. A cached copy of the page can still load, so a visible page does not prove that the permission is granted.

### With `npx cap run android --url`

Nothing to do. The CLI declares the permission only while it builds the app, so `android/app/src/main/AndroidManifest.xml` stays as it was. After the install, it grants the permission with `adb` and restarts the app.

If the command is ended while Gradle builds the app, two lines stay in `AndroidManifest.xml`: the comment `<!-- capacitor:local-network -->` and the `<uses-permission>` line below it. `npx cap sync` does not remove them. The next run with `--url` does. Or delete the two lines.

This does not add the permission to the project. An app whose own code connects to devices on the local network must still declare and request the permission itself (see `references/troubleshooting-android.md`).

### Without `--url`

This is the case when `server.url` is set in the Capacitor configuration and the app is started in another way, for example from Android Studio.

1. Declare the permission in `android/app/src/main/AndroidManifest.xml`, inside the `<manifest>` tag:

   ```diff
        <uses-permission android:name="android.permission.INTERNET" />
   +    <uses-permission android:name="android.permission.ACCESS_LOCAL_NETWORK" />
    </manifest>
   ```

2. Build and install the app. Then grant the permission:

   ```bash
   adb shell pm grant <APP_ID> android.permission.ACCESS_LOCAL_NETWORK
   ```

   `<APP_ID>` is the `applicationId` in `android/app/build.gradle`. Android removes the grant when the app data is cleared or the app is uninstalled. Run the command again after that.

3. Without `adb`, the user can grant it on the device: **Settings** > **Apps** > the app > **Permissions** > **Nearby devices** > **Allow**. The menu names can differ per device. The entry only appears when the app declares the permission.

4. If the app itself never connects to the local network, remove the line from `AndroidManifest.xml` again before a release build.

Official guide: https://capacitorjs.com/docs/v9/guides/live-reload#live-reload-on-android-17

## Desktop Platforms

On the Electron and Tauri platforms, set `server.url` to the local dev server (for example `http://localhost:5173`) and run the platform with its full package name. See the `capacitor-platforms` skill.

## Troubleshooting

- **Device cannot reach the dev server**: Verify both are on the same network. Check if a firewall is blocking the port. Open the dev server URL in the browser of the device.
- **Android emulator cannot connect**: The emulator has its own network. Use `10.0.2.2` to reach the host machine from the emulator, or use `--forwardPorts` with `npx cap run`.
- **iOS simulator works but physical device does not**: The simulator shares the host network. Physical devices need the LAN IP. Verify the device is on the same Wi-Fi.
- **Blank screen with an HTTP dev server on Android**: Cleartext traffic is disabled by default as of API 28. Set `server.cleartext: true` together with `server.url`.
- **`net::ERR_LOCAL_NETWORK_PERMISSION_MISSING` on Android 17**: The app has no local network permission. See "Android 17" above.
- **`npx cap run` rejects a live reload option**: `--live-reload`, `-l`, `--host`, `--port` and `--https` only exist up to Capacitor 8. `--url` only exists in Capacitor 9. Use the command of the installed version (Option A).
- **Changes not reflecting**: Verify the dev server is running and the URL in `capacitor.config.ts` is correct. Check the WebView's network requests in the browser developer tools.

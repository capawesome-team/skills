# Android Configuration

The Firebase project and the `google-services.json` file are covered in `references/firebase-setup.md`.

## Notification Icon

If no icon is specified, Android uses the application icon. A push icon must be white pixels on a transparent background. An application icon usually does not look like this, so Android shows a white square or circle. Provide a separate icon for push notifications.

Add a push notification icon to `android/app/src/main/AndroidManifest.xml` inside the `<application>` tag:

```diff
 <application>
+    <meta-data android:name="com.google.firebase.messaging.default_notification_icon" android:resource="@mipmap/push_notification_icon" />
 </application>
```

The icon must be **white pixels on a transparent background**. Place the PNG file as `push_notification_icon.png` in each density folder:

- `android/app/src/main/res/mipmap-mdpi/push_notification_icon.png`
- `android/app/src/main/res/mipmap-hdpi/push_notification_icon.png`
- `android/app/src/main/res/mipmap-xhdpi/push_notification_icon.png`
- `android/app/src/main/res/mipmap-xxhdpi/push_notification_icon.png`
- `android/app/src/main/res/mipmap-xxxhdpi/push_notification_icon.png`

The file name must match the name in the `android:resource` attribute. If the user does not have a push notification icon yet, ask for one. Do not add the `<meta-data>` entry before the files exist, because the build fails on a missing resource.

## Notification Color (Optional)

Add a default notification accent color in `android/app/src/main/AndroidManifest.xml` inside the `<application>` tag:

```diff
 <application>
+    <meta-data android:name="com.google.firebase.messaging.default_notification_color" android:resource="@color/colorAccent" />
 </application>
```

Ensure the color resource exists in `android/app/src/main/res/values/colors.xml`.

## Enable Firebase Installation IDs (Plugin Version 9)

Apply this section only for the **Installation ID flow** that Step 1 of `SKILL.md` recorded. Skip it for the token flow and for plugin version 8 or older.

Never add the entry without the user's yes. Step 1 of `SKILL.md` asks for it when the project does not have the switch on yet.

Check first:

```bash
grep -c "firebase_messaging_installation_id_enabled" android/app/src/main/AndroidManifest.xml
```

If the count is `0`, add the entry to `android/app/src/main/AndroidManifest.xml` inside the `<application>` tag:

```diff
 <application>
+    <meta-data android:name="firebase_messaging_installation_id_enabled" android:value="true" />
 </application>
```

If the count is above `0`, the entry exists. Read it in the file. With `android:value="true"` the switch is on. Change nothing. With `android:value="false"` the switch is off. Set the value to `true`. Never add a second entry:

```diff
-    <meta-data android:name="firebase_messaging_installation_id_enabled" android:value="false" />
+    <meta-data android:name="firebase_messaging_installation_id_enabled" android:value="true" />
```

The entry switches the app from FCM registration tokens to Firebase Installation IDs on Android:

- With the entry set to `true`, `register()` and `unregister()` work. `getToken()` and `deleteToken()` reject, and the `tokenReceived` event is no longer emitted.
- Without the entry, or with the entry set to `false`, `getToken()`, `deleteToken()` and `tokenReceived` work. They are deprecated in plugin version 9. `register()` and `unregister()` reject.

Set the switch on iOS too, see `references/ios-setup.md`. Then one code path works on both platforms.

## Prevent Auto Initialization (Optional)

When the app instance is registered, the library uploads the identifier and configuration data to Firebase. To prevent automatic registration, disable Analytics collection and FCM auto initialization. Add these entries to `android/app/src/main/AndroidManifest.xml` inside the `<application>` tag:

```diff
 <application>
+    <meta-data android:name="firebase_messaging_auto_init_enabled" android:value="false" />
+    <meta-data android:name="firebase_analytics_collection_enabled" android:value="false" />
 </application>
```

Only apply this if the user explicitly requests to control when the registration occurs. What turns it on again depends on the flow:

- **Token flow**: A call to `getToken()` enables auto initialization again.
- **Installation ID flow**: `register()` does not change auto initialization. While it is off, the app instance registers only when the app calls `register()`. Call `register()` at every app start.

## Firebase Messaging Version

The plugin states the version of `com.google.firebase:firebase-messaging` that it uses: `26.0.3` in plugin version 9, `25.0.1` in plugin version 8, `24.1.0` in plugin version 7, `23.4.1` in plugin version 6. Change nothing unless the project has a dependency conflict with another plugin.

### Plugin Version 9

The plugin no longer reads the `firebaseMessagingVersion` variable from `android/variables.gradle`. Check whether the project still sets it:

```bash
grep -n "firebaseMessagingVersion" android/variables.gradle
```

- **No output**: Change nothing.
- **A line**: The plugin ignores the value. Another plugin can still read it, for example `@capacitor/push-notifications`. Check with `grep -rn "firebaseMessagingVersion" node_modules --include=build.gradle`. Remove the variable only if this command prints nothing.

Only with a dependency conflict: set the version in `android/app/build.gradle`. Never set a version below `26.0.2`. With an older version a topic call can stay open for good, for example when the server refuses it or when it starts without a network.

```diff
 dependencies {
+    constraints {
+        implementation('com.google.firebase:firebase-messaging') {
+            version {
+                strictly '26.0.3'
+            }
+        }
+    }
 }
```

### Plugin Version 8 and Older

Check whether the project sets its own version:

```bash
grep -n "firebaseMessagingVersion" android/variables.gradle
```

- **No output**: The default of the plugin applies. Change nothing.
- **Dependency conflict with another plugin**: Only then add the variable to `android/variables.gradle`. Use the default of the installed plugin version. The example is for plugin version 8:

  ```diff
   ext {
  +    firebaseMessagingVersion = '25.0.1'
   }
  ```

## API Key Restrictions (Plugin Version 9)

From `firebase-messaging` 26.0.2 on, the Firebase SDK sends topic requests directly to the FCM Registration API. If the API key of the Android app has API restrictions, the FCM Registration API and the Firebase Installations API must be on its allowlist. Otherwise topic calls fail.

The agent cannot check this. Ask the user whether the API key has API restrictions. If yes, the user adds the two APIs to the allowlist of the key in the Google Cloud console.

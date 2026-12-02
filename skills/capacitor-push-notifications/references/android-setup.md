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

## Prevent Auto Initialization (Optional)

When a registration token is generated, the library uploads the identifier and configuration data to Firebase. To prevent token autogeneration, disable Analytics collection and FCM auto initialization. Add these entries to `android/app/src/main/AndroidManifest.xml` inside the `<application>` tag:

```diff
 <application>
+    <meta-data android:name="firebase_messaging_auto_init_enabled" android:value="false" />
+    <meta-data android:name="firebase_analytics_collection_enabled" android:value="false" />
 </application>
```

Only apply this if the user explicitly requests to control when token registration occurs. A call to `getToken()` enables auto initialization again.

## Firebase Messaging Version (Optional)

The plugin uses a default version of `com.google.firebase:firebase-messaging`: `25.0.1` in plugin version 8, `24.1.0` in plugin version 7, `23.4.1` in plugin version 6.

Only if the user encounters dependency conflicts with other plugins, set the version in `android/variables.gradle`:

```diff
 ext {
+    firebaseMessagingVersion = '25.0.1'
 }
```

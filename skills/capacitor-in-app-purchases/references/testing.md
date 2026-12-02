# Testing In-App Purchases

Neither store charges real money during testing, but each needs its own setup. Most of these steps need a signed-in person and a device. Give them to the user and wait for the result.

## iOS Testing

Apple offers two approaches: sandbox testing and StoreKit testing in Xcode.

### Option 1: Sandbox Testing

Sandbox testing uses test accounts to simulate purchases against Apple's sandbox environment.

#### Create a Sandbox Test Account

1. In [App Store Connect](https://appstoreconnect.apple.com), navigate to **Users and Access** > **Sandbox**.
2. Click **+** to create a new sandbox tester.
3. Use a unique email address that is **not** associated with any real Apple ID.
4. Set a password and fill in the required fields.

#### Test on a Device

1. On the iOS device, go to **Settings** > **App Store** > **Sandbox Account** and sign in with the sandbox tester credentials.
2. List the devices and run a development build of the app on one of them:
   ```bash
   npx cap run ios --list
   npx cap run ios --target <DEVICE_ID>
   ```
3. Trigger a purchase in the app. The system payment sheet will display "[Environment: Sandbox]".
4. Sandbox subscriptions renew at accelerated rates:
   - 1 week = 3 minutes
   - 1 month = 5 minutes
   - 2 months = 10 minutes
   - 3 months = 15 minutes
   - 6 months = 30 minutes
   - 1 year = 1 hour
5. Sandbox subscriptions auto-renew up to 12 times, then expire.

#### Important Notes

- Sandbox accounts work on physical devices and on simulators. Prefer a physical device for the final check before a release.
- Do not sign into the sandbox account via the main App Store sign-in (Settings > Apple ID). Use only the Sandbox Account section.
- If prompted for a password during purchase, enter the sandbox account password.
- Changes to product metadata can take up to an hour to reach the sandbox environment.

### Option 2: StoreKit Testing in Xcode

StoreKit Testing uses a local configuration file to simulate purchases without connecting to Apple's servers. It requires iOS 14 or later. It suits early UI work before the products exist in App Store Connect.

This option needs Xcode. Hand these steps to the user.

#### Set Up StoreKit Configuration

1. In Xcode, select **File** > **New** > **File** > **StoreKit Configuration File**.
2. Name the file (e.g., `StoreKitConfig.storekit`) and save it in the project.
3. Add products to the configuration file matching the product IDs created in App Store Connect.
4. In the Xcode scheme settings (**Product** > **Scheme** > **Edit Scheme** > **Run** > **Options**), set **StoreKit Configuration** to the created file.

#### Run and Test

1. Build and run the app from Xcode in the Simulator or on a physical device.
2. Purchases complete instantly without authentication prompts.
3. Use the **Transaction Manager** in Xcode (Debug > StoreKit > Manage Transactions) to view, approve, refund, or modify transactions.

#### Advantages

- Works in the Simulator.
- No sandbox account required.
- Instant transactions.
- Full control over transaction states (refunds, renewals, failures).

#### Limitations

- Does not test the real payment flow or Apple server communication.
- Not suitable for testing server-side validation.

## Android Testing

### Set Up Internal Testing

1. In [Google Play Console](https://play.google.com/console), navigate to the app > **Testing** > **Internal testing**.
2. Create a new release and upload a signed AAB or APK.
3. Add testers by email under the internal testing track's **Testers** tab.
4. Share the opt-in link with testers so they can install the app from Google Play.

### Configure License Testing

1. In Google Play Console, navigate to **Settings** > **License testing**.
2. Add the Gmail addresses of the testers.
3. Set the **License response** to `RESPOND_NORMALLY` for realistic testing.

### Test on a Device

1. The tester must install the app **from Google Play** via the internal testing opt-in link. A build installed from a local APK cannot make purchases.
2. Launch the app and trigger a purchase. The Google Play payment sheet will display "This is a test order" for license testers.
3. License testers can buy every product without being charged.

### Important Notes

- The app must be installed from Google Play — sideloaded APKs cannot make purchases.
- There may be a delay of several hours between uploading a new build and it being available for testers.
- Test subscriptions of license testers renew on a shortened schedule.
- If no products are returned or a purchase fails with `PRODUCT_UNAVAILABLE`, verify:
  1. The product and its base plans are active in Google Play Console.
  2. The installed version code exists on a testing track.
  3. The app's `applicationId` in `android/app/build.gradle` matches the package name in Google Play Console.
  4. The app was installed from Google Play (not sideloaded).
  5. The tester's Google account is added to License testing.

See [Test Google Play Billing](https://developer.android.com/google/play/billing/test) for more details.

## What to Test

Run each case once per platform before a release:

1. **Purchase**: Buy each product type. Verify the content is delivered and `finishTransaction(...)` runs.
2. **Consumable twice** (Android): Buy the same consumable two times in a row. The second purchase fails with `PRODUCT_ALREADY_OWNED` if `isConsumable: true` is missing.
3. **Cancel**: Close the payment sheet. The app must treat `USER_CANCELED` as a normal result.
4. **Interrupted purchase**: Force-close the app right after the payment and start it again. The unfinished transaction check must deliver the content.
5. **Restore**: Reinstall the app or use a second device and verify that `syncTransactions()` (Capawesome) or `restorePurchases()` (RevenueCat) recovers the purchases.
6. **Expired subscription**: Wait for a test subscription to expire and verify that access is removed.

## General Debugging Tips

- **Check product IDs** — ensure the product IDs in code exactly match those in App Store Connect and Google Play Console (case-sensitive).
- **Read the error code**: Capawesome Purchases rejects with a `code` such as `PENDING` or `PRODUCT_UNAVAILABLE`. Log `error.code` together with `error.message`.
- **Enable verbose logging with RevenueCat**: Call `Purchases.setLogLevel({ level: LOG_LEVEL.VERBOSE })` during development.
- **Read the native logs**: Use `adb logcat` on Android and the Xcode console on iOS.

# Android Signing Certificates

To build signed Android apps in Capawesome Cloud, upload a signing certificate. It consists of a Java Keystore file (`.jks` or `.keystore`), the keystore password, the key alias, and the key password.

## Step 1: Find Out What the User Has

Ask the user whether a keystore for this app already exists.

- **The app is already on Google Play**: the same upload key must be used. Do not create a new keystore. Ask for the path of the existing file.
- **A keystore exists**: ask for the path of the file and for the key alias. Continue with Step 3.
- **No keystore exists**: continue with Step 2.

Never ask for a password in the chat. See "Handle Secrets Safely" in `SKILL.md`.

## Step 2: Create a Keystore

Only the user can do this step, because the tools ask for passwords. Give the user one of these ways and wait until they confirm:

**keytool** (part of the JDK). The command asks for the keystore password, the name and organization, and the key password:

```bash
keytool -genkey -v -keystore my-release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias my-key-alias
```

The file `my-release-key.jks` is created in the current directory. The key alias is the value after `-alias`.

**Online generator**: https://capawesome.io/tools/android-keystore-generator/

**Android Studio**:

1. Open Android Studio.
2. Click **Build > Generate Signed Bundle / APK**.
3. Choose **Android App Bundle** or **APK**, click **Next**.
4. Click **Create new...** to generate a new keystore.
5. Fill in keystore path, password, key alias, key password, validity, and certificate info.
6. Click **OK**.

**Important:** The user must store the keystore and the passwords safely. If they are lost, the app can no longer be updated with the same key. The keystore must never be committed. Make sure Git ignores it:

```diff
+*.jks
+*.keystore
```

## Step 3: Upload via CLI

The passwords are references to environment variables. Check that they are set without printing them:

```bash
test -n "$ANDROID_KEYSTORE_PASSWORD" && echo set || echo missing
test -n "$ANDROID_KEY_PASSWORD" && echo set || echo missing
```

If one is missing, give the user the upload command below and ask them to export both variables and to run the command in their own terminal.

```bash
npx @capawesome/cli apps:certificates:create \
  --app-id <APP_ID> \
  --name "Production Android Key" \
  --platform android \
  --file <PATH_TO_KEYSTORE> \
  --password "$ANDROID_KEYSTORE_PASSWORD" \
  --key-alias <KEY_ALIAS> \
  --key-password "$ANDROID_KEY_PASSWORD" \
  --yes \
  --json
```

Options:
- `--name`: Name of the certificate in Capawesome Cloud. It is the value of `--certificate` in a build.
- `--file`: Path to the `.jks` or `.keystore` file
- `--password`: Keystore password
- `--key-alias`: Alias of the signing key within the keystore
- `--key-password`: Password for the key alias. Leave it out if the key has no password of its own.
- `--yes`: Skips the optional questions.

Do not pass `--type`. It is deprecated. The certificate type is detected automatically.

The output is `{ "id": "<CERTIFICATE_ID>" }`.

## Upload via Console (Alternative)

The user navigates to [Signing Certificates](https://console.cloud.capawesome.io/apps/_/certificates) and provides:

- **Name**: Descriptive name (e.g., "Production Android Key")
- **Platform**: `Android`
- **Keystore File**: The `.jks` or `.keystore` file
- **Keystore Password**: Password for the keystore
- **Key Alias**: Alias of the signing key
- **Key Password**: Password for the key alias

## Use the Certificate in a Build

```bash
npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform android --type release --git-ref <GIT_REF> --certificate "Production Android Key" --detached --json --yes
```

## List Certificates

```bash
npx @capawesome/cli apps:certificates:list --app-id <APP_ID> --platform android --json
```

## Change the Passwords or the Alias of a Certificate

```bash
npx @capawesome/cli apps:certificates:update --app-id <APP_ID> --certificate-id <CERTIFICATE_ID> --password "$ANDROID_KEYSTORE_PASSWORD" --key-alias <KEY_ALIAS> --key-password "$ANDROID_KEY_PASSWORD"
```

## Delete a Certificate

Ask the user first.

```bash
npx @capawesome/cli apps:certificates:delete --app-id <APP_ID> --name "Production Android Key" --platform android --yes
```

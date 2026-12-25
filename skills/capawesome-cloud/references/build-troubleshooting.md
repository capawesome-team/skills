# Troubleshooting

Common native build errors and their solutions.

## First: Read the Failure Summary and the Logs

```bash
npx @capawesome/cli apps:builds:failure-summary --app-id <APP_ID> --build-id <BUILD_ID>
npx @capawesome/cli apps:builds:logs --app-id <APP_ID> --build-id <BUILD_ID>
```

The failure summary comes from Capawesome Cloud Assist (AI). It names the cause and a fix and can take up to a minute. The same summary is behind the **Ask AI** button on the build page in the Console.

Read the final state and the status message:

```bash
npx @capawesome/cli apps:builds:get --app-id <APP_ID> --build-id <BUILD_ID> --json
```

| `job.status` | Meaning |
| --- | --- |
| `failed` | A step of the build failed. Read the logs. |
| `canceled` | Someone canceled the build. |
| `rejected` | Capawesome Cloud did not accept the job. Read `job.statusMessage`. |
| `timed_out` | The build ran longer than the maximum duration of a build. |

After a fix in the project, commit and push it before the next Git build. A Git build uses the pushed code.

## The Build Does Not Contain My Change

**Cause:** A Git build checks out the reference from the remote repository. Local changes that are not committed and pushed are missing.

**Fix:** Run `git status --porcelain` and `git log origin/<GIT_REF>..HEAD --oneline`. Commit and push after the user agrees, or build the local folder with `--path .` instead of `--git-ref`.

## Error: `invalid source release: 21`

**Cause:** Wrong Java version for the build.

**Fix:** Set `JAVA_VERSION` environment variable to a supported version (e.g., `17` or `21`). For Capacitor 7, Java 21 is the default. Read https://capawesome.io/docs/cloud/native-builds/override-java-version.md for the version that fits the Android Gradle Plugin. For one build: `--variable JAVA_VERSION=21`.

## Error: `JavaScript heap out of memory`

**Cause:** Node.js runs out of memory during the web build step. Default heap limit is ~2 GB.

**Fix (Option 1):** Add `NODE_OPTIONS` as an environment variable with value `--max-old-space-size=4096` (4 GB). Try `8192` (8 GB) if still insufficient.

**Fix (Option 2):** Set `NODE_OPTIONS` in the build script in `package.json`:

```json
"capawesome:build": "NODE_OPTIONS='--max-old-space-size=4096' npm run build"
```

## Error: `EEXIST: file already exists` During `npm install -g pnpm`

**Cause:** `capawesome.config.json` installs a package manager that is already on the build machine.

**Fix:** Remove `npm install -g pnpm` or `npm install -g yarn` from `dependencyInstallCommand`. Call `pnpm` or `yarn` directly. See `build-configuration.md`.

## Build fails with authentication error

**Cause:** CLI not authenticated or token expired.

**Fix:** Check with `npx @capawesome/cli whoami`. If it fails, the user signs in again in their own terminal:

```bash
npx @capawesome/cli login
```

For CI/CD, check that the secret `CAPAWESOME_TOKEN` is set and valid and that the job exposes it as an environment variable.

## Build fails with missing signing certificate

**Cause:** No certificate uploaded or wrong certificate name specified.

**Fix:** List existing certificates and compare the name with the value of `--certificate`:

```bash
npx @capawesome/cli apps:certificates:list --app-id <APP_ID> --json
```

Upload a certificate if missing. See `certificates-android.md` or `certificates-ios.md`.

## Build fails with expired provisioning profile

**Cause:** iOS provisioning profile has expired (typically after one year).

**Fix:** The user creates a new provisioning profile in the [Apple Developer Portal](https://developer.apple.com/account) and downloads it. Then upload it to Capawesome Cloud. See `certificates-ios.md`.

## iOS build fails with code signing error

**Cause:** Certificate and provisioning profile do not fit each other, the bundle ID, or the build type.

**Fix:**
- Use a development certificate and profile for `development` builds, and a distribution certificate and profile for `ad-hoc`, `app-store`, and `enterprise` builds. Profiles that do not fit the build type are ignored.
- Check that the provisioning profile was created for the bundle ID of the app. With a native configuration the bundle ID is the one of the configuration.
- For apps with extensions or a watchOS app, every target needs its own profile. For bundle IDs that do not follow the pattern of the main app set `IOS_PROVISIONING_PROFILE_MAP`. See `build-guides.md`.

## Error: `No matching client found for package name`

**Cause:** A native configuration changed the `applicationId`, and `google-services.json` has no client entry for it.

**Fix:** The user adds an Android app with the new package name to the Firebase project. Commit the new `google-services.json`.

## Web build step fails

**Cause:** Missing or incorrect build script.

**Fix:** Ensure `package.json` has either a `capawesome:build` or `build` script. If using `capawesome.config.json`, verify `webBuildCommand` is correct. See `build-configuration.md`.

## Private package cannot be installed

**Cause:** The registry or the token of a private npm package is missing in the build.

**Fix:** Add `.npmrc` to the repository and the token as an environment secret, and select the environment for the build. For Premium SDKs the organization must also have selected the SDK on the Billing page. See `build-guides.md`.

## Android build fails with Gradle error

**Cause:** Java version incompatibility with the Android Gradle Plugin.

**Fix:** Check the Gradle Plugin version in `android/build.gradle` and set the correct `JAVA_VERSION` environment variable. See `build-guides.md` (Override Java Version section).

## New builds do not start

**Cause:** The included build minutes and the spend limit of the organization are used up.

**Fix:** The user raises the spend limit on the Billing page of the organization (`https://console.cloud.capawesome.io/organizations/<ORGANIZATION_ID>/billing`) or waits for the next month. See https://capawesome.io/pricing/.

## Still stuck

Give the user the build URL (`https://console.cloud.capawesome.io/apps/<APP_ID>/builds/<BUILD_ID>`) and point them to the support page: https://capawesome.io/docs/support/

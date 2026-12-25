# App Store Publishing

Submit native builds from Capawesome Cloud to App Store Connect (TestFlight and the App Store), Google Play, Huawei AppGallery, and Firebase App Distribution.

App Store Publishing works with every native build of Capawesome Cloud, whether the app is a Capacitor, Cordova, or native project. No framework-specific configuration is required.

Two terms:

- A **destination** holds the credentials and the settings of one store target. It is created once.
- A **deployment** sends one build to one destination.

`<APP_ID>` comes from Step 3 of `SKILL.md`.

## Contents

- Step 1: Check the Prerequisites
- Step 2: Choose the Destination Type
- Step 3: Create the Destination
- Step 4: Verify the Destination
- Step 5: Deploy a Build
- Step 6: Track the Deployment
- Build and Deploy in One Command
- Release Notes
- TestFlight Beta Groups and App Review
- Submit Automatically With an Automation
- Manage Destinations
- Troubleshooting

## Step 1: Check the Prerequisites

1. **A signed build exists or can be created.** A store needs a signed build: `release` for Android, `app-store` for iOS. Firebase App Distribution needs `ad-hoc`, `development`, or `enterprise` for iOS. Check the certificates of the app:

```bash
npx @capawesome/cli apps:certificates:list --app-id <APP_ID> --json
```

If the list has no certificate for the platform, do Step 7 of `native-builds.md` first.

2. **The app exists in the store.** The user must have created the app record in App Store Connect, in the Google Play Console, in AppGallery Connect, or in the Firebase project.
3. **Google Play only:** the first version of the app was uploaded by hand in the Google Play Console. This is a rule of Google Play.

Tell the user which credentials they must create (Step 3). An agent cannot create them.

## Step 2: Choose the Destination Type

| Target | `--platform` | `--type` | Credentials |
| --- | --- | --- | --- |
| TestFlight and the App Store | `ios` | `apple-app-store-connect` | App Store Connect API key (recommended) or Apple ID with app-specific password |
| Google Play | `android` | `google-play` | Google service account key file |
| Huawei AppGallery | `android` | `huawei-appgallery` | AppGallery Connect API client |
| Firebase App Distribution (test builds) | `android` or `ios` | `firebase-app-distribution` | Google service account key file |

If the user said "the stores" without more detail, set up App Store Connect for iOS and Google Play for Android, one after the other. Create one destination per platform.

## Step 3: Create the Destination

Key files (`.p8`, service account `.json`) must not be committed. Check that the path is outside the repository or ignored by Git: `git check-ignore <PATH>` prints the path when it is ignored.

### App Store Connect With an API Key (Recommended)

Read `apple-app-store-credentials.md`. The user provides the Team ID, the `.p8` file, the Key ID, and the Issuer ID. These IDs are not secret. The `.p8` file is.

```bash
npx @capawesome/cli apps:destinations:create \
  --app-id <APP_ID> \
  --name "<DESTINATION_NAME>" \
  --platform ios \
  --type apple-app-store-connect \
  --apple-team-id <TEAM_ID> \
  --apple-api-key-file <PATH_TO_P8_FILE> \
  --apple-api-key-id <KEY_ID> \
  --apple-issuer-id <ISSUER_ID> \
  --json
```

All four Apple options are required. Without `--apple-api-key-id` the command fails.

### App Store Connect With Apple ID and Password

Use this only when the user cannot create an API key. Release notes, beta groups, and App Review submission do not work with this method. The app-specific password is a secret. Pass it as an environment variable reference:

```bash
npx @capawesome/cli apps:destinations:create \
  --app-id <APP_ID> \
  --name "<DESTINATION_NAME>" \
  --platform ios \
  --type apple-app-store-connect \
  --apple-team-id <TEAM_ID> \
  --apple-id <APPLE_ID_EMAIL> \
  --apple-app-id <APPLE_APP_ID> \
  --apple-app-password "$APPLE_APP_PASSWORD" \
  --json
```

### Google Play

Read `google-play-store-credentials.md`. The user provides the service account JSON key file. Decide the other values:

- **Package name**: `applicationId` in `android/app/build.gradle` (Capacitor) or the `id` attribute of `<widget>` in `config.xml` (Cordova).
- **Track**: `internal`, `alpha`, `beta`, or `production`. Use `internal` unless the user named a track.
- **Publishing format**: `aab` (recommended, required for new apps) or `apk`.
- **Release status**: `draft` or `completed`. Use `draft` for the first release on a track. With `completed` the release is published on the track at once.

```bash
npx @capawesome/cli apps:destinations:create \
  --app-id <APP_ID> \
  --name "<DESTINATION_NAME>" \
  --platform android \
  --type google-play \
  --android-package-name <PACKAGE_NAME> \
  --google-play-track <TRACK> \
  --android-build-artifact-type aab \
  --android-release-status draft \
  --google-service-account-key-file <PATH_TO_JSON_KEY> \
  --json
```

Add `--default-language <LANGUAGE>` (for example `de-DE`) when the default language of the store listing is not `en-US`. It is the language of the default release notes text.

### Huawei AppGallery

The user creates an API client for the AppGallery Connect API with the right to publish apps in AppGallery Connect and provides the app ID, the client ID, and the client secret. The client secret is a secret:

```bash
npx @capawesome/cli apps:destinations:create \
  --app-id <APP_ID> \
  --name "<DESTINATION_NAME>" \
  --platform android \
  --type huawei-appgallery \
  --huawei-app-id <HUAWEI_APP_ID> \
  --huawei-client-id <HUAWEI_CLIENT_ID> \
  --huawei-client-secret "$HUAWEI_CLIENT_SECRET" \
  --android-build-artifact-type aab \
  --android-release-status draft \
  --json
```

With the release status `draft` the build is only uploaded. With `completed` the version is also submitted for review.

### Firebase App Distribution

The user provides a service account JSON key file. The service account needs the role **Firebase App Distribution Admin** in the Google Cloud project of the Firebase project. The Firebase app ID has the form `1:<projectNumber>:<platform>:<hash>` and is shown in the Firebase console under **Project settings** > **General** > **Your apps**. Use the app ID of the same platform as the destination.

```bash
npx @capawesome/cli apps:destinations:create \
  --app-id <APP_ID> \
  --name "<DESTINATION_NAME>" \
  --platform android \
  --type firebase-app-distribution \
  --firebase-app-id <FIREBASE_APP_ID> \
  --firebase-tester-group <GROUP_ALIAS> \
  --android-build-artifact-type apk \
  --google-service-account-key-file <PATH_TO_JSON_KEY> \
  --json
```

- `--firebase-tester-group` takes the alias of a tester group. Repeat it for more groups (up to 20). Always pass at least one group. Without the option the CLI asks a question in a terminal. Ask the user for the alias of a group if it is not known.
- Android: use `apk` unless the Firebase app is linked to Google Play. `aab` needs that link.
- iOS: use `--platform ios` and leave out `--android-build-artifact-type`. Testers can only install builds of type `ad-hoc`, `development`, or `enterprise`.

## Step 4: Verify the Destination

Every create command prints `{ "id": "<DESTINATION_ID>" }`. List the destinations:

```bash
npx @capawesome/cli apps:destinations:list --app-id <APP_ID> --json
```

Check that the new destination is in the list with the right name and platform.

## Step 5: Deploy a Build

Find a succeeded build of the right platform and type. The list is one way, the build number from the user is another:

```bash
npx @capawesome/cli apps:builds:list --app-id <APP_ID> --platform ios --limit 10 --json
```

Use a build with `job.status` `succeeded` and the type `app-store` (iOS) or `release` (Android). If there is none, create a signed build first (Step 7 of `native-builds.md`).

A deployment to a production track or with App Review submission reaches real users or Apple's review. Ask the user before starting it.

Create the deployment:

```bash
npx @capawesome/cli apps:deployments:create \
  --app-id <APP_ID> \
  --build-id <BUILD_ID> \
  --destination "<DESTINATION_NAME>" \
  --detached \
  --json
```

Use `--build-number <BUILD_NUMBER>` instead of `--build-id` when only the number is known. The last block of the output is `{ "id": "<DEPLOYMENT_ID>" }`. The deployment page is `https://console.cloud.capawesome.io/apps/<APP_ID>/deployments/<DEPLOYMENT_ID>`.

Without `--detached` the command prints the log, waits for the end, and exits with `1` when the deployment fails. In that form add `--failure-summary`. Without it the CLI asks a question in a terminal when the deployment fails. A deployment takes longer when it waits for Apple or Huawei to process the build. Apple usually needs 10 to 30 minutes. The time of a deployment counts toward the build minutes.

## Step 6: Track the Deployment

```bash
npx @capawesome/cli apps:deployments:get --app-id <APP_ID> --deployment-id <DEPLOYMENT_ID> --json
```

Read `job.status`: `queued`, `pending`, and `in_progress` mean wait 30 seconds and read again. `succeeded` means the build was handed to the store. `failed`, `canceled`, `rejected`, and `timed_out` mean it was not.

After a failure:

```bash
npx @capawesome/cli apps:deployments:failure-summary --app-id <APP_ID> --deployment-id <DEPLOYMENT_ID>
npx @capawesome/cli apps:deployments:logs --app-id <APP_ID> --deployment-id <DEPLOYMENT_ID>
```

A succeeded deployment means the build was submitted. It is not live yet. Tell the user what comes next:

- **App Store Connect**: Apple processes the build, usually in 10 to 30 minutes. Then it is in TestFlight for internal groups with automatic distribution. A release on the App Store is done in App Store Connect, unless the destination submits for App Review.
- **Google Play**: the build is on the track of the destination. With the release status `draft` the user finishes the release in the Google Play Console.
- **Huawei AppGallery**: the build is in AppGallery Connect. With `completed` it is in review.
- **Firebase App Distribution**: the build is with the tester groups of the destination.

## Build and Deploy in One Command

`--destination` on `apps:builds:create` deploys the build right after it succeeds. It cannot be combined with `--detached`, so the command waits for the build and the deployment. If the deployment fails, the CLI asks a question in a terminal. This form fits pipelines and users at a terminal. An agent should use the two steps instead: build first (Step 4 and Step 5 of `native-builds.md`), then do Step 5 above.

```bash
npx @capawesome/cli apps:builds:create \
  --app-id <APP_ID> \
  --platform ios \
  --type app-store \
  --git-ref <GIT_REF> \
  --certificate "<CERTIFICATE_NAME>" \
  --destination "<DESTINATION_NAME>" \
  --failure-summary \
  --yes
```

For Android use `--platform android --type release`. `--failure-summary` prints an explanation when the build fails. Without it the CLI asks a question in a terminal after a failed build.

## Release Notes

Release notes are optional. They consist of a default text and optional translations by locale (for example `de-DE`). Without them the release notes in the store stay as they are.

```bash
npx @capawesome/cli apps:deployments:create \
  --app-id <APP_ID> \
  --build-id <BUILD_ID> \
  --destination "<DESTINATION_NAME>" \
  --release-notes "Bug fixes and performance improvements." \
  --release-notes-locale de-DE="Fehlerbehebungen und Leistungsverbesserungen." \
  --detached \
  --json
```

Or keep all texts in a JSON file with a `default` key and pass it with `--release-notes-file <FILE>`. This option cannot be combined with the other two:

```json
{
  "default": "Bug fixes and performance improvements.",
  "de-DE": "Fehlerbehebungen und Leistungsverbesserungen."
}
```

The same three options work on `apps:builds:create` together with `--destination`.

| Destination | Where the notes appear | Limit per language |
| --- | --- | --- |
| App Store Connect | **What to Test** in TestFlight (default text only). With App Review submission also **What's New** of the App Store version, with translations. Needs an API key. | 4,000 characters |
| Google Play | **What's new** of the track release | 500 characters |
| Huawei AppGallery | **New features** of the app version | 500 characters |
| Firebase App Distribution | Release notes of the release (default text only) | 4,000 characters |

Rules:

- Release notes cannot be changed after the deployment is created.
- Apple rejects **What's New** on the very first App Store version of an app. Deploy that version without release notes when the destination submits for App Review.
- A translation for a language that the App Store listing does not have creates a new localization. Pass translations only for existing languages.

## TestFlight Beta Groups and App Review

Every deployment to an App Store Connect destination uploads the build to TestFlight. With an API key the destination can do more. Set the options when the destination is created, or later with `apps:destinations:update`:

```bash
npx @capawesome/cli apps:destinations:update \
  --app-id <APP_ID> \
  --destination-id <DESTINATION_ID> \
  --apple-beta-group "External Testers" \
  --apple-submit-for-review \
  --apple-release-type manual \
  --apple-reject-if-possible
```

- `--apple-beta-group`: name of an external TestFlight beta group, exactly as in App Store Connect. Repeat it for more groups (up to 20). `--apple-beta-group=` removes all groups.
- `--apple-submit-for-review`: submit the build for App Review after the upload. `--apple-submit-for-review false` turns it off.
- `--apple-release-type`: `manual` (the user releases the approved version) or `after-approval` (Apple releases it after approval).
- `--apple-reject-if-possible`: cancel a submission that waits for review before the new one is sent. `--apple-reject-if-possible false` turns it off.

Prerequisites that the user must meet:

- `ios/App/App/Info.plist` (Capacitor) declares `ITSAppUsesNonExemptEncryption`. Without it the deployment fails before the upload. Capawesome Cloud never answers the export compliance question for the user. Ask the user which value applies. For an app that only uses exempt encryption such as HTTPS:

```diff
 <dict>
+	<key>ITSAppUsesNonExemptEncryption</key>
+	<false/>
```

  This is a native change. Commit it, push it, and create a new build before deploying.
- The **Test Information** of the app is filled in under **TestFlight** in App Store Connect. Beta App Review needs it.
- The App Store listing (screenshots, description) is complete in App Store Connect. A deployment only sets **What's New**.

A destination with beta groups needs release notes on every deployment. They become **What to Test**.

## Submit Automatically With an Automation

Attach the destination to an automation to build and submit on every tag or push. Read "Submit to a Store Automatically" in `automations.md`. An automation cannot add release notes, so do not use it with an App Store Connect destination that has beta groups.

## Manage Destinations

List and read:

```bash
npx @capawesome/cli apps:destinations:list --app-id <APP_ID> --json
npx @capawesome/cli apps:destinations:get --app-id <APP_ID> --name "<DESTINATION_NAME>" --platform <ios|android> --json
```

Change. The destination is selected by its ID. `--name` sets a new name:

```bash
npx @capawesome/cli apps:destinations:update --app-id <APP_ID> --destination-id <DESTINATION_ID> --google-play-track production
```

Delete. Ask the user first:

```bash
npx @capawesome/cli apps:destinations:delete --app-id <APP_ID> --name "<DESTINATION_NAME>" --platform <ios|android> --yes
```

List deployments and cancel a running one:

```bash
npx @capawesome/cli apps:deployments:list --app-id <APP_ID> --limit 10 --json
npx @capawesome/cli apps:deployments:cancel --app-id <APP_ID> --deployment-id <DEPLOYMENT_ID>
```

Read `cli-commands.md` for every option.

## Troubleshooting

- **The build does not appear in TestFlight** → Apple needs time to process it. Other causes: the build number was not raised, privacy descriptions are missing in `Info.plist`, wrong Team ID, or the account has less than the App Manager role. Apple sends processing errors by email to the account.
- **`Info.plist must declare ITSAppUsesNonExemptEncryption`** → See "TestFlight Beta Groups and App Review".
- **`No changelog provided`** → The destination has beta groups and the deployment has no release notes. Add `--release-notes`, or remove the beta groups.
- **Release notes or App Review options are rejected** → The destination uses Apple ID and password. These features need an API key.
- **`Cannot verify client's JWT headers`** → Apple cannot verify the API key. Check that the Key ID belongs to the `.p8` file and that the Issuer ID is the one shown on the **Team Keys** page. If all are right, the user creates a new Team Key with the App Manager role. Then the user replaces the key of the destination in the Console, or a new destination is created with the new key.
- **The first App Store version fails with release notes** → Deploy it without release notes.
- **Google Play rejects the submission** → The first version was not uploaded by hand, the service account lacks the Release permissions, or the package name, track, or release status of the destination do not fit the app.
- **Huawei: a version is under review** → AppGallery Connect accepts no new submission while another version is in review. The user withdraws it there, then deploy again.
- **Firebase: an iOS App Store build fails** → Testers cannot install `app-store` builds. Use an `ad-hoc`, `development`, or `enterprise` build.

Public documentation: https://capawesome.io/docs/cloud/app-store-publishing.md

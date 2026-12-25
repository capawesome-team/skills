# Native Builds

Build native iOS and Android apps in the cloud using Capawesome Cloud.

Native Builds works with **Capacitor**, **Cordova**, and **native** iOS/Android projects. The build flow is the same for all of them. Capawesome Cloud installs the dependencies, runs the web build, and builds the native project on a hosted macOS machine. The dependency step and the web build step are skipped for native-only projects without a JavaScript toolchain. No Cordova-specific configuration is required.

Builds use the build minutes of the plan. See https://capawesome.io/pricing/.

`<APP_ID>` and `<ORGANIZATION_ID>` come from Step 2 and Step 3 of `SKILL.md`.

## Contents

- Step 1: Choose the Build Source
- Step 2: Connect the Git Repository
- Step 3: Check What a Git Build Contains
- Step 4: Create the First Build
- Step 5: Wait for the Build and Read Its State
- Step 6: Use the Build
- Step 7: Sign Builds
- Step 8: Configure the Build (Optional)
- Next Steps

## Step 1: Choose the Build Source

| Source | Option | Use it when | Limits |
| --- | --- | --- | --- |
| Connected Git repository | `--git-ref <BRANCH_TAG_OR_SHA>` | Default. Required for Automations and for builds started in the Console. | Builds only code that is pushed to the remote repository. |
| Local folder | `--path .` | No Git remote, no Git connection, a quick first build, or a build of changes that are not pushed. | Experimental. The build shows no Git data. It cannot be started again in the Console. It cannot be used with Automations. |
| Zip file at a URL | `--url <HTTPS_URL>` | The source is already packed and hosted. | Experimental. |

### Check the Git State

A Git build checks out the given reference from the remote repository. The local folder is not used. Changes that are not committed and pushed are missing in the build. This also holds for changes that this skill made, such as a new plugin or a changed configuration file. So check the Git state before choosing the source. Run these in the project folder:

1. `git remote get-url origin`. If it fails, the project has no Git remote.
2. `git rev-parse --abbrev-ref HEAD`. This is the branch. Use it as `<GIT_REF>` unless the user named another branch, tag, or commit.
3. `git ls-remote --heads origin <GIT_REF>`. Empty output means that the branch is not on the remote.
4. `git status --porcelain`. It lists local changes that are not committed.
5. `git log origin/<GIT_REF>..HEAD --oneline`. It lists commits that are not pushed.

### Decide

Use the first rule that fits:

1. **No Git remote** (item 1 failed): build with `--path .`. Skip Step 2 and Step 3.
2. **The user asked for a build of a branch, a tag, or a commit:** build from Git with that reference. If items 4 or 5 print something, tell the user that these changes are not part of the build.
3. **The remote holds the current state** (item 3 prints the branch, items 4 and 5 print nothing): build from Git with `--git-ref <GIT_REF>`.
4. **The remote does not hold the current state** (the branch is missing on the remote, or items 4 or 5 print something): the first build uses `--path .`, so that it holds the local changes. Tell the user that the build comes from the local folder and why. Do not commit or push without asking. The Git link of Step 2 can still be made now. Later builds from Git and Automations need it.

With `--path` the CLI packs the folder, leaves out everything that `.gitignore` ignores, and uploads the archive. The folder must hold a `package.json` file. The upload is deleted when the build ends.

## Step 2: Connect the Git Repository

Skip this step when the project has no Git remote or the source is `--url`.

A build from Git and every automation need this step. A build with `--path .` does not need it. Do it anyway when the project has a Git remote, so that later builds from Git and Automations work. If it turns out that this step needs the user (no usable Git connection) and the first build uses `--path .`, do not wait for the user. Continue with Step 4 and name the open point in the final summary.

A Git connection belongs to the organization and holds the access to a Git provider. An app is then linked to one repository of that connection.

### Check for a Git Connection

The response of this call holds many fields per connection. The command prints only the four that are needed, one connection per line: the ID, the provider, `ok` or `broken`, and the name:

```bash
npx @capawesome/cli api '/v1/organizations/<ORGANIZATION_ID>/git-connections?restricted=false' | node -e 'let s="";process.stdin.on("data",d=>s+=d).on("end",()=>{for(const c of JSON.parse(s))console.log(c.id,c.provider,c.brokenAt?"broken":"ok",c.name)})'
```

Use only `id`, `name`, and `provider` of a connection. Do not repeat other fields of the response to the user. A connection is `broken` when its field `brokenAt` holds a date. A broken connection no longer works. Ignore it and never use it. The user can repair it on `https://console.cloud.capawesome.io/organizations/<ORGANIZATION_ID>/git`.

Find the provider and the owner of the repository in the output of `git remote get-url origin`. The host gives the provider: `github.com` is `github`, `gitlab.com` is `gitlab`, `bitbucket.org` is `bitbucket`, and an Azure DevOps host is `azure_devops`. The owner is the first part of the path, for example `my-org` in `github.com/my-org/my-app`.

Choose the connection from the lines with `ok` and the provider of the repository:

- **No line:** a person must create a connection, or repair the broken one. Tell the user to open `https://console.cloud.capawesome.io/organizations/<ORGANIZATION_ID>/git`, to click **Create Git connection**, to select the provider, and to give access to the repository. For GitHub the **GitHub App** method is the recommended one. Wait until the user confirms, then run the check again.
- **One line:** use its ID as `<GIT_CONNECTION_ID>`.
- **More than one line:** take the connection whose name fits the owner of the repository. If exactly one fits, use its ID. If two fit or none fits, ask the user which connection to use. Show only the names.

### Link the Repository

Run this in the project folder. It needs no browser and asks no question:

```bash
npx @capawesome/cli apps:link --app-id <APP_ID> --git-connection-id <GIT_CONNECTION_ID>
```

The command reads the repository from the Git remote `origin`. Always pass `--git-connection-id`. Without it the CLI takes the first connection of the organization for the provider, which can be a broken one or the one of another account.

Expected output: `Repository connected successfully.`

Errors:

- `No <provider> git connection found in the organization.` → Do "Check for a Git Connection".
- `Unsupported git provider for hostname "<host>".` → `apps:link` only knows `github.com`, `gitlab.com`, `bitbucket.org`, and Azure DevOps hosts. For a self-hosted server, Gitea, or a Git (HTTP/S) connection, tell the user to open `https://console.cloud.capawesome.io/apps/<APP_ID>/git`, to click **Connect Git repository**, and to select the connection and the repository.
- `Could not read the git remote URL.` → The folder is not a Git repository or has no remote `origin`.
- The link fails although a connection exists → The connection may have no access to the repository. For a GitHub App connection the user adds the repository to the Capawesome Cloud GitHub App on GitHub.

To remove the link: `npx @capawesome/cli apps:unlink --app-id <APP_ID> --yes`.

## Step 3: Check What a Git Build Contains

Skip this step when the build of Step 4 uses `--path` or `--url`. Step 1 made that choice.

A build with `--git-ref` holds only what is pushed. Step 1 checked this for the first build. The state changes with every edit, so do the check again before every later build from Git:

1. Run items 2 to 5 of "Check the Git State" in Step 1 again.
2. If item 3 prints nothing, or items 4 or 5 print something that the build needs, tell the user. Then either commit and push after the user agrees, or build with `--path .` instead.

## Step 4: Create the First Build

Start with an unsigned build. It needs no certificate: `debug` on Android, `simulator` on iOS.

Android:

```bash
npx @capawesome/cli apps:builds:create \
  --app-id <APP_ID> \
  --platform android \
  --type debug \
  --git-ref <GIT_REF> \
  --detached \
  --json \
  --yes
```

iOS:

```bash
npx @capawesome/cli apps:builds:create \
  --app-id <APP_ID> \
  --platform ios \
  --type simulator \
  --git-ref <GIT_REF> \
  --detached \
  --json \
  --yes
```

To build the local folder, replace `--git-ref <GIT_REF>` with `--path .`.

The last block of the output is:

```json
{
  "id": "<BUILD_ID>",
  "numberAsString": "<BUILD_NUMBER>"
}
```

The build page is `https://console.cloud.capawesome.io/apps/<APP_ID>/builds/<BUILD_ID>`.

More options:

- `--certificate "<CERTIFICATE_NAME>"`: sign the build. See Step 7.
- `--environment <ENVIRONMENT_NAME>`: use an environment. See `environments.md`.
- `--variable KEY=value`: set a variable for this build only. Not for secrets.
- `--configuration <CONFIGURATION_NAME>`: apply a native configuration. See `build-configuration.md`.
- `--stack <STACK>`: select a build stack. Do not select `macos-sequoia` for a new setup, because it is deprecated. Read https://capawesome.io/docs/cloud/native-builds/build-stacks.md for the software versions of each stack.

Read `build-types.md` for all build types.

## Step 5: Wait for the Build and Read Its State

With `--detached` the command returns as soon as the build is created. The state of the build is in the field `job.status` of this output:

```bash
npx @capawesome/cli apps:builds:get --app-id <APP_ID> --build-id <BUILD_ID> --json
```

Do not search the text of the output for `status`. Such a search can match more than one field, for example `statusMessage`. Read `job.status` with Node.js, which every machine with the CLI has. This prints only the state:

```bash
npx @capawesome/cli apps:builds:get --app-id <APP_ID> --build-id <BUILD_ID> --json | node -e 'let s="";process.stdin.on("data",d=>s+=d).on("end",()=>{try{console.log(JSON.parse(s).job.status)}catch{console.log("unknown")}})'
```

| `job.status` | Final | Meaning | Action |
| --- | --- | --- | --- |
| `queued` | No | Waits for a free machine. | Wait 30 seconds and read again. |
| `pending` | No | A machine picks up the job. | Wait 30 seconds and read again. |
| `in_progress` | No | The build runs. | Wait 30 seconds and read again. |
| `succeeded` | Yes | The build is done. | Continue with Step 6. |
| `failed`, `canceled`, `rejected`, `timed_out` | Yes | The build ended without a result. | Read the failure summary below. |

To wait, run this loop. It reads the state every 30 seconds. It ends on a final state or after 16 tries, which is about 8 minutes:

```bash
for i in $(seq 1 16); do
  STATUS=$(npx @capawesome/cli apps:builds:get --app-id <APP_ID> --build-id <BUILD_ID> --json | node -e 'let s="";process.stdin.on("data",d=>s+=d).on("end",()=>{try{console.log(JSON.parse(s).job.status)}catch{console.log("unknown")}})')
  echo "$i: $STATUS"
  case "$STATUS" in
    succeeded|failed|canceled|rejected|timed_out) break ;;
  esac
  sleep 30
done
```

- The last line shows the state. `unknown` means that the state could not be read in that try, for example because of a network error.
- Lower the number `16` when the shell tool allows less than 8 minutes for one command.
- If the last line shows no final state, run the loop again. Stop after 45 minutes in total and tell the user. Give the user the build page.

A first debug build usually takes a few minutes.

Without `--detached` the command prints the build log, waits for the end, and exits with `1` when the build does not succeed. Use this form only when the shell tool allows a long wait. In this form the options `--apk`, `--aab`, `--ipa`, `--app`, `--zip`, `--share`, `--failure-summary`, and `--destination` can be added. Always add `--failure-summary` in this form. Without it the CLI asks a question in a terminal when the build fails.

### Read the Logs

```bash
npx @capawesome/cli apps:builds:logs --app-id <APP_ID> --build-id <BUILD_ID>
```

For a running build this command prints new lines until the build ends, so it blocks. Run it after the build reached a final state.

### Explain a Failed Build

```bash
npx @capawesome/cli apps:builds:failure-summary --app-id <APP_ID> --build-id <BUILD_ID>
```

Capawesome Cloud Assist reads the log and prints the cause and a fix. It can take up to a minute. Then read `build-troubleshooting.md`.

### Cancel a Build

```bash
npx @capawesome/cli apps:builds:cancel --app-id <APP_ID> --build-id <BUILD_ID>
```

## Step 6: Use the Build

### Download the Artifacts

An Android build produces an `.apk` and an `.aab` per application module. An iOS build produces an `.ipa`, or a zipped `.app` for the type `simulator`.

```bash
# Android
npx @capawesome/cli apps:builds:download --app-id <APP_ID> --build-id <BUILD_ID> --apk ./app.apk
npx @capawesome/cli apps:builds:download --app-id <APP_ID> --build-id <BUILD_ID> --aab ./app.aab

# iOS
npx @capawesome/cli apps:builds:download --app-id <APP_ID> --build-id <BUILD_ID> --ipa ./app.ipa
npx @capawesome/cli apps:builds:download --app-id <APP_ID> --build-id <BUILD_ID> --app ./app.zip
```

Pass at least one artifact option. For a project with a Wear OS, Android TV, or Automotive module add `--form-factor watch`, `--form-factor tv`, or `--form-factor automotive`.

### Run the Build on an Emulator or Simulator

Android builds of type `debug` or `release` run on a local Android emulator. iOS builds run only with the type `simulator` and only on a Mac with Xcode.

1. List the local devices: `emulator -list-avds` for Android (the tool is in the `emulator` folder of the Android SDK), `xcrun simctl list devices available` for iOS.
2. Run the build on one of them:

```bash
# Android, by AVD ID
npx @capawesome/cli apps:builds:run --app-id <APP_ID> --build-id <BUILD_ID> --target <AVD_ID>

# iOS, by simulator name
npx @capawesome/cli apps:builds:run --app-id <APP_ID> --build-id <BUILD_ID> --target-name "<SIMULATOR_NAME>"
```

The CLI downloads the artifact, starts the device, installs the app, and launches it. If no emulator or simulator exists, tell the user to create one in Android Studio or Xcode.

### Share the Build With Testers

A share link is public. Everyone with the link can open the page and install the build. Build logs are not shown. Ask the user before creating one.

```bash
npx @capawesome/cli apps:builds:share --app-id <APP_ID> --build-id <BUILD_ID> --description "<WHAT_TO_TEST>" --expires-in-days 7 --json
```

The output holds `webUrl` (the share page) and `qrCodeUrl` (a PNG image of a QR code). Give `webUrl` to the user. Revoke the link with:

```bash
npx @capawesome/cli apps:builds:unshare --app-id <APP_ID> --build-id <BUILD_ID> --yes
```

### Install the Build on a Device

This needs the user. Tell them to open the build page, to click **Install**, and to scan the QR code with the device.

- Android: a `debug` APK installs directly. The device must allow installs from unknown sources.
- iOS: a `simulator` build cannot be installed on a device. The user needs a signed `development` or `ad-hoc` build whose provisioning profile includes the device.

## Step 7: Sign Builds

Skip this step for unsigned builds (`debug` on Android, `simulator` on iOS). Signed builds are `release` on Android and `development`, `ad-hoc`, `app-store`, and `enterprise` on iOS. A store submission needs a signed build.

First check for existing certificates:

```bash
npx @capawesome/cli apps:certificates:list --app-id <APP_ID> --json
```

### Android

Read `certificates-android.md` when the user has no keystore. Upload the keystore. The passwords are environment variable references. See "Handle Secrets Safely" in `SKILL.md`:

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

### iOS

Read `certificates-ios.md` to find out whether the user has a `.p12` file and a provisioning profile, and how to get the missing files. Upload both:

```bash
npx @capawesome/cli apps:certificates:create \
  --app-id <APP_ID> \
  --name "Production iOS Certificate" \
  --platform ios \
  --file <PATH_TO_P12> \
  --password "$IOS_CERTIFICATE_PASSWORD" \
  --provisioning-profile <PATH_TO_MOBILEPROVISION> \
  --yes \
  --json
```

Do not pass `--type`. It is deprecated. The certificate type is detected automatically.

### Create a Signed Build

Add `--certificate` with the name of the certificate:

```bash
# Android release
npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform android --type release --git-ref <GIT_REF> --certificate "Production Android Key" --detached --json --yes

# iOS App Store
npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform ios --type app-store --git-ref <GIT_REF> --certificate "Production iOS Certificate" --detached --json --yes
```

Then do Step 5 again.

## Step 8: Configure the Build (Optional)

Do these only when the project or the user needs them:

- **Environment variables and secrets**: read `environments.md`.
- **Monorepo, app in a subfolder, pnpm, Yarn, bun, custom build commands**: create `capawesome.config.json`. Read `build-configuration.md`.
- **A command before or after the build**, for example to upload the finished app to a test service: add a build hook to `capawesome.config.json`. Read the Build Hooks part of `build-configuration.md`.
- **Another app name or package name per build**: use a native configuration. Read `build-configuration.md`.
- **Version numbers and other native settings**: use Trapeze. Read `build-configuration.md` and `build-guides.md`.
- **Xcode, Node.js, or Java version**: read https://capawesome.io/docs/cloud/native-builds/build-stacks.md for the versions of each stack. Set one with the variable `XCODE_VERSION`, `NODE_VERSION`, or `JAVA_VERSION`.
- **Premium SDKs or other private npm packages**: read `build-guides.md`.

## Next Steps

- **Start the same build again without passing every option**: save the settings with `apps:buildpresets:create` and pass `--preset "<BUILD_PRESET_NAME>"` to `apps:builds:create`. Read the Build Presets part of `cli-commands.md`.
- **Build on every push or tag**: read `automations.md`.
- **Submit the build to a store**: read `app-store-publishing.md`.
- **Start builds from an external pipeline**: read `native-build-ci-cd-integrations.md`.
- **Common errors**: read `build-troubleshooting.md`.

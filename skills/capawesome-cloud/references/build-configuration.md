# Build Configuration

How a native build installs dependencies, builds the web assets, and sets the app name, the package name, and other native settings.

## Contents

- capawesome.config.json
- Build Hooks
- Monorepos and Subfolders
- pnpm, Yarn, and bun
- Web Build Script Priority
- Native Configurations
- Native Configuration Overwriting (Trapeze)

## capawesome.config.json

A standard project needs no configuration file. Create `capawesome.config.json` only for a monorepo, an app in a subfolder, another package manager, custom build commands, or a build hook.

The file always sits in the **root of the Git repository**, also when the app lives in a subfolder. Commit and push it. A Git build reads it from the repository.

```json
{
  "$schema": "https://capawesome.io/schemas/capawesome.config.schema.json",
  "cloud": {
    "apps": [
      {
        "appId": "<APP_ID>",
        "baseDir": "apps/my-app",
        "dependencyInstallCommand": "npm install",
        "webBuildCommand": "npm run build"
      }
    ]
  }
}
```

### Options

- `$schema`: Address of the JSON Schema of the file. Always write this line. An editor then completes the options and marks an unknown key. A build ignores an unknown key without an error. VS Code loads the schema only after the user trusts the domain `capawesome.io` once. Tell the user to do that when VS Code marks the line as untrusted.
- `cloud.apps[].appId` **(required)**: Capawesome Cloud app ID (UUID).
- `cloud.apps[].baseDir`: Folder of the app inside the repository. All commands run from here. Default: the root of the repository.
- `cloud.apps[].dependencyInstallCommand`: Command that installs the dependencies. Default: `npm ci` if a `package-lock.json` exists, otherwise `npm install`. The default is skipped for a project without a `package.json`. A custom command always runs.
- `cloud.apps[].webBuildCommand`: Command that builds the web assets. Default: `npm run capawesome:build` if `package.json` has that script, otherwise `npm run build`. Skipped for native Android and iOS apps.
- `cloud.apps[].hooks.preBuild`: Command that runs before the build. See [Build Hooks](#build-hooks).
- `cloud.apps[].hooks.postBuild`: Command that runs after the build. See [Build Hooks](#build-hooks).

Every command runs from `baseDir` in a bash shell of its own with `errexit` and `pipefail`. Files a command writes stay for the later steps of the build. Environment variables a command exports do not reach later steps. To set a variable for the whole build, use an environment (see `environments.md`).

## Build Hooks

A build hook is a shell command that Capawesome Cloud runs at a fixed point of a build. Hooks work for every app type. Add a `hooks` object to the entry of the app:

```json
{
  "cloud": {
    "apps": [
      {
        "appId": "<APP_ID>",
        "hooks": {
          "preBuild": "bash scripts/before-build.sh",
          "postBuild": "bash scripts/after-build.sh"
        }
      }
    ]
  }
}
```

- `preBuild` runs after the dependencies are installed and the native configuration is applied, before the web build, the platform sync and the native build.
- `postBuild` runs after the app is built and signed, before the artifacts are stored.

Rules:

- The value of a hook is one string that runs as a bash command line. For several steps, add a script file to the repository and call it with `bash <path>`. Start that file with `set -eo pipefail`, because a script file does not get `errexit` and `pipefail` from the hook.
- Write the names exactly as `preBuild` and `postBuild`. A hook with another name is ignored without an error.
- A hook that fails also fails the build. After a failed `postBuild` hook no artifact is stored.
- Never write into the web assets folder (for example `dist` or `www`) in a `preBuild` hook. Capawesome Cloud skips the web build when that folder already holds files.
- In a Cordova app, change the native project in a Cordova `after_prepare` hook and not in `preBuild`. `cordova prepare` creates the native project after the `preBuild` hook.
- A hook runs on every build of the app, also on a web build. Read `CI_PLATFORM` and `CI_BUILD_TYPE` in the script to limit it to some builds.
- The `postBuild` hook gets `CI_IPA_PATH` for an iOS build and `CI_APK_PATH` and `CI_AAB_PATH` for an Android build. A variable is not set when the build has no such file, as for a web build or an iOS simulator build.
- No hook runs after a failed build or during a store submission. To react to the result of a build or a submission, use a webhook with the `job.finished` event. The user creates it in the Console, see https://capawesome.io/docs/cloud/webhooks.md.

Example of `scripts/after-build.sh` as a `postBuild` script that uploads the app to BrowserStack. Store `BROWSERSTACK_USERNAME` as a variable and `BROWSERSTACK_ACCESS_KEY` as a secret of the environment of the build:

```bash
set -eo pipefail

app_path="${CI_IPA_PATH:-${CI_APK_PATH:-}}"
if [ -z "$app_path" ]; then
  exit 0
fi

curl --fail-with-body --silent --show-error \
  -u "$BROWSERSTACK_USERNAME:$BROWSERSTACK_ACCESS_KEY" \
  -X POST "https://api-cloud.browserstack.com/app-automate/upload" \
  -F "file=@$app_path"
```

## Monorepos and Subfolders

### App in a Subfolder

Point `baseDir` at the folder of the app. Several apps of one repository can be listed. Each entry maps one folder to one app ID:

```json
{
  "cloud": {
    "apps": [
      {
        "appId": "<APP_ID_1>",
        "baseDir": "apps/my-app1"
      },
      {
        "appId": "<APP_ID_2>",
        "baseDir": "apps/my-app2"
      }
    ]
  }
}
```

With only `baseDir` set, dependencies are installed and the web assets are built inside that folder.

### Workspace With Shared Dependencies

In an npm, pnpm, or Yarn workspace the dependencies are installed at the root of the workspace. Every command runs from `baseDir`, so step up to the root first. Adjust the number of `../` segments to the depth of the app folder:

```json
{
  "cloud": {
    "apps": [
      {
        "appId": "<APP_ID>",
        "baseDir": "packages/app1",
        "dependencyInstallCommand": "cd ../.. && npm install",
        "webBuildCommand": "cd ../.. && npm run build --workspace=app1"
      }
    ]
  }
}
```

The native part of the build still runs in `baseDir`, where the `android` and `ios` folders are.

## pnpm, Yarn, and bun

The build machines already have npm, pnpm, Yarn, and bun. Call the package manager directly. Do **not** install it with `npm install -g pnpm` or `npm install -g yarn`. That breaks the build with `EEXIST: file already exists`.

pnpm:

```json
{
  "cloud": {
    "apps": [
      {
        "appId": "<APP_ID>",
        "dependencyInstallCommand": "pnpm install --frozen-lockfile",
        "webBuildCommand": "pnpm build"
      }
    ]
  }
}
```

Yarn:

```json
{
  "cloud": {
    "apps": [
      {
        "appId": "<APP_ID>",
        "dependencyInstallCommand": "yarn install --immutable",
        "webBuildCommand": "yarn build"
      }
    ]
  }
}
```

bun:

```json
{
  "cloud": {
    "apps": [
      {
        "appId": "<APP_ID>",
        "dependencyInstallCommand": "bun install --frozen-lockfile",
        "webBuildCommand": "bun run build"
      }
    ]
  }
}
```

To pin the version of pnpm or Yarn, add the `packageManager` field to `package.json`. Corepack is enabled on the build machines and uses that version:

```diff
 {
+  "packageManager": "pnpm@9.12.0"
 }
```

Decide by the lockfile of the project: `pnpm-lock.yaml` means pnpm, `yarn.lock` means Yarn, `bun.lock` or `bun.lockb` means bun, `package-lock.json` means npm (no configuration needed).

## Web Build Script Priority

Capawesome Cloud determines the web build script in this order:

1. `capawesome:build` script in `package.json` (if defined)
2. `build` script in `package.json`
3. Build fails if neither exists

The `webBuildCommand` in `capawesome.config.json` overrides this detection.

Use `capawesome:build` when the cloud build needs other flags than the local build:

```json
{
  "scripts": {
    "build": "ionic build",
    "capawesome:build": "ionic build --prod"
  }
}
```

## Native Configurations

A native configuration is a named record of the app in Capawesome Cloud. It sets the **display name** and the **package name** (application ID on Android, bundle ID on iOS) of a native build right before the build starts. Both fields are optional. An empty field leaves the project value untouched. Use it for white-label apps and for development, staging, and production variants. It needs no extra tooling.

Create one:

```bash
npx @capawesome/cli apps:configurations:create \
  --app-id <APP_ID> \
  --name staging \
  --display-name "My App (Staging)" \
  --package-name com.example.app.staging \
  --json
```

Use it in a build:

```bash
npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform ios --type app-store --git-ref <GIT_REF> --certificate "<CERTIFICATE_NAME>" --configuration staging --detached --json --yes
```

Make it the default of the app, so that every build without `--configuration` uses it. An empty string clears the default:

```bash
npx @capawesome/cli apps:update --app-id <APP_ID> --configuration staging
```

List, change, and delete:

```bash
npx @capawesome/cli apps:configurations:list --app-id <APP_ID> --json
npx @capawesome/cli apps:configurations:update --app-id <APP_ID> --configuration-id <CONFIGURATION_ID> --display-name "My App" --json
npx @capawesome/cli apps:configurations:delete --app-id <APP_ID> --name staging --yes
```

Rules:

- Names are unique per app. Upper and lower case do not count.
- Android and iOS only. A web build cannot use one.
- The default native configuration of the app is **not** applied to builds that an automation starts. Pass `--configuration` to the automation instead.
- It is applied after the dependencies are installed and before the web build script runs.

What is rewritten:

- **Android**: `applicationId` in the `build.gradle` (or `build.gradle.kts`) of every module that declares one. The string resources `app_name` and `title_activity_main`. The string resources `package_name` and `custom_url_scheme` only while they still hold the previous application ID. The `namespace` stays untouched.
- **iOS**: `PRODUCT_BUNDLE_IDENTIFIER` in `App.xcodeproj/project.pbxproj` and `CFBundleDisplayName` in the `Info.plist` of the main app target. The bundle ID is replaced as a prefix in all targets, so app extensions keep their suffix. With a main target that moves from `com.example.app` to `com.example.staging`, `com.example.app.ShareExtension` becomes `com.example.staging.ShareExtension`.
- **Cordova**: the `id` attribute of `<widget>` and the `<name>` element in `config.xml`.

Warnings to pass on to the user:

- **Firebase**: `google-services.json` must hold a client entry for the new `applicationId`. Otherwise the build fails with `No matching client found for package name`.
- **iOS signing**: a signed build needs a provisioning profile for the new bundle ID. Upload it to the signing certificate that the build uses.

## Native Configuration Overwriting (Trapeze)

For everything that a native configuration does not cover (version names, build numbers, entitlements, other edits of `Info.plist`, `build.gradle`, and `AndroidManifest.xml`), use [Trapeze](https://trapeze.dev/). Trapeze runs in the web build script, after the native configuration was applied. If both change the same value, the Trapeze value wins.

### Install Trapeze

```bash
npm install --save-dev @trapezedev/configure
```

### Create capawesome.yml

Place `capawesome.yml` in the project root:

```yaml
platforms:
  android:
    packageName: com.example.myapp
    appName: My App
  ios:
    bundleId: com.example.myapp
    displayName: My App
```

### Add Build Script

Add to `package.json`:

```json
{
  "scripts": {
    "capawesome:build": "if [ \"$CI_PLATFORM\" = \"ios\" ] || [ \"$CI_PLATFORM\" = \"android\" ]; then npx trapeze run capawesome.yml -y --$CI_PLATFORM; fi && npm run build"
  }
}
```

The `capawesome:build` script runs Trapeze for iOS and Android before the web build. The `$CI_PLATFORM` variable is set automatically by Capawesome Cloud.

### Using Environment Variables in Trapeze

Define variables in `capawesome.yml`:

```yaml
vars:
  APP_ID:
  APP_NAME:

platforms:
  android:
    packageName: $APP_ID
    appName: $APP_NAME
  ios:
    bundleId: $APP_ID
    displayName: $APP_NAME
```

Set `APP_ID` and `APP_NAME` in the Capawesome Cloud environment. Different environments can have different values. See `environments.md`.

Default values can be specified:

```yaml
vars:
  APP_ID:
    default: com.example.default
```

Read `build-guides.md` for build numbers that count up on their own.

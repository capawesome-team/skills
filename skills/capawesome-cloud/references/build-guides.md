# Advanced Guides

## Contents

- Auto-Increment Build Numbers
- Custom iOS Provisioning Profiles for Multiple Targets
- Premium SDKs in Cloud Builds
- Other Private npm Packages
- Git Access and Git LFS in Build Scripts
- Override Java Version
- Web Build Script

## Auto-Increment Build Numbers

Use `CI_BUILD_NUMBER` with Trapeze to automatically increment build numbers.

### Prerequisites

Install Trapeze and set up the build script (see `build-configuration.md`, "Native Configuration Overwriting" section).

### Configuration

Create `capawesome.yml` in the project root:

```yaml
vars:
  CI_BUILD_NUMBER:
    default: 1

platforms:
  android:
    versionCode: $CI_BUILD_NUMBER
  ios:
    buildNumber: $CI_BUILD_NUMBER
```

The default value `1` is used for local development. In Capawesome Cloud, `CI_BUILD_NUMBER` auto-increments with each build.

On Android the mapping reaches the phone module only. A Wear OS, Android TV, or Automotive module needs a version code of its own.

Versioned Live Update channels (`production-<VERSION_NAME>`) are built from the version name, so a new build number does not change the channel. Only an app that builds its channels from the version code subscribes to a new channel with every new build number. For such an app, create that channel and upload the bundle to it after each native release.

### Combine with Version Name

```yaml
vars:
  VERSION_NAME:
  CI_BUILD_NUMBER:
    default: 1

platforms:
  android:
    versionName: $VERSION_NAME
    versionCode: $CI_BUILD_NUMBER
  ios:
    version: $VERSION_NAME
    buildNumber: $CI_BUILD_NUMBER
```

Set `VERSION_NAME` (e.g., `1.0.0`) in the Capawesome Cloud environment.

### Custom Starting Number

Set the next build number of the app. It must be greater than the latest build number:

```bash
npx @capawesome/cli apps:update --app-id <APP_ID> --next-build-number <NUMBER>
```

Alternatively, add an offset in the build script:

```json
{
  "scripts": {
    "capawesome:build": "CI_BUILD_NUMBER=$(($CI_BUILD_NUMBER + 1000)); if [ \"$CI_PLATFORM\" = \"ios\" ] || [ \"$CI_PLATFORM\" = \"android\" ]; then npx trapeze run capawesome.yml -y --$CI_PLATFORM; fi && npm run build"
  }
}
```

Replace `1000` with the desired offset.

## Custom iOS Provisioning Profiles for Multiple Targets

Capawesome Cloud reads all provisioning profiles of the signing certificate of the build, ignores profiles that do not fit the build type, and matches the rest to the targets by bundle ID. The part of a bundle ID after the bundle ID of the main app is taken as the target name: a profile for `com.example.app.Widget` goes to the target `Widget` of the app `com.example.app`. No setup is needed when every extra target follows this pattern.

If the bundle ID of a target does not start with the bundle ID of the main app, or if the rest of it is not the target name, set the environment variable `IOS_PROVISIONING_PROFILE_MAP` to a JSON object that maps bundle IDs to target names. Only the targets that the automatic detection cannot find are needed.

App extensions with other bundle IDs:

```json
{"com.example.wireguard":"WireGuardExtension","com.example.tunnelprovider":"PacketTunnel"}
```

A watchOS companion app (`com.example.app.watchkitapp`, target `App Watch App`):

```json
{"com.example.app.watchkitapp":"App Watch App"}
```

Set the variable in the environment of the build (see `environments.md`) and select that environment for the build.

A build fails with `Provisioning profile "<name>" has app ID "<id>", which does not match the bundle ID "<id>"` when a target has no profile of its own. Check that the profile of the target is uploaded to the certificate of the build, that it was created for the bundle ID of the target, that its type fits the build type, and that the mapping names the exact target.

## Premium SDKs in Cloud Builds

The Capawesome Premium SDKs (`@capawesome-team/*` packages) are installed from the private registry `https://npm.registry.capawesome.io` with a license key. A cloud build needs the key as an environment secret.

The Premium SDKs that an organization can use depend on its plan. The organization selects them in the Billing settings of the Console. See https://capawesome.io/pricing/.

What the user must have done before (only a person can do it):

1. Selected the Premium SDKs of the organization on the **Billing** page of the Console (`https://console.cloud.capawesome.io/organizations/<ORGANIZATION_ID>/billing`). A license key can only install the selected SDKs.
2. Created a license key on the **License keys** page (`https://console.cloud.capawesome.io/organizations/<ORGANIZATION_ID>/license-keys`).

Steps:

1. Choose the file for the two registry lines. Check whether the project `.npmrc` already has a token line for the registry. The command prints only a count, or nothing if the file does not exist:

```bash
test -f .npmrc && grep -c '^//npm.registry.capawesome.io/:_authToken' .npmrc
```

- It prints `1` or more: the project already uses its `.npmrc` for this. Keep it and write nothing.
- Otherwise: create the separate file `.npmrc.capawesome` in the project root with the two lines below. Do not write them into the project `.npmrc`. A token line there wins over the npm configuration of the user account, which is how the `capacitor-plugins` skill sets up local installs, and every local `npm install` would fail with `401 Unauthorized`.

The file holds a reference to a variable, not the key, so it can be committed:

```
@capawesome-team:registry=https://npm.registry.capawesome.io
//npm.registry.capawesome.io/:_authToken=${CAPAWESOME_NPM_REGISTRY_TOKEN}
```

2. Ask the user to create a file `.env.capawesome` in the project root with the line `CAPAWESOME_NPM_REGISTRY_TOKEN=<LICENSE_KEY>`. Do not read or print the file. Make sure Git ignores it:

```diff
+.env.capawesome
```

3. Store the key as a secret of an environment:

```bash
npx @capawesome/cli apps:environments:create --app-id <APP_ID> --name production --json
npx @capawesome/cli apps:environments:set --app-id <APP_ID> --name production --secret-file .env.capawesome
```

Only with the separate file `.npmrc.capawesome`: also add the environment variable `NPM_CONFIG_USERCONFIG`, so that the build reads that file. If the file is not in the root of the repository, adjust the path:

```bash
npx @capawesome/cli apps:environments:set --app-id <APP_ID> --name production --variable "NPM_CONFIG_USERCONFIG=/tmp/capawesome/repo/.npmrc.capawesome"
```

4. Use the environment in every build and in every automation with `--environment production`. Also make it the default environment of the app, so that builds started in the Console have it preselected:

```bash
npx @capawesome/cli apps:update --app-id <APP_ID> --environment production
```

For the local installation of a Premium SDK read the `capacitor-plugins` skill. There the user configures npm for the user account with two `npm config set` commands.

## Other Private npm Packages

To install private npm packages from another registry during builds:

1. Add an environment secret (e.g., `NPM_REGISTRY_TOKEN`) with the auth token from the npm registry provider. Use `--secret-file` as shown above.

2. Create `.npmrc` in the project root:

```
@your-scope:registry=https://your-registry.example.com
//your-registry.example.com/:_authToken=${NPM_REGISTRY_TOKEN}
```

Replace `@your-scope`, the registry URL, and `NPM_REGISTRY_TOKEN` with the actual values.

### Separate Local and CI Config

If local development breaks with the new `.npmrc`:

1. Create `.npmrc.capawesome` with the registry config.
2. Add the environment variable `NPM_CONFIG_USERCONFIG` with the value `/tmp/capawesome/repo/.npmrc.capawesome`. If the file is not in the root of the repository, adjust the path.

## Git Access and Git LFS in Build Scripts

Capawesome Cloud clones only the commit that is built. Git commands in build scripts can reach the linked repository without extra setup, for example to fetch tags for versioning:

```bash
git fetch --tags origin
git describe --tags
```

To reach another repository, store a token as an environment secret and use it in the build script.

Git LFS files are downloaded with the checkout. To skip all of them, set the variable `GIT_LFS_SKIP_SMUDGE` to `1` in the environment or as an ad hoc variable. To skip only some paths, add `fetchexclude` to a `.lfsconfig` file in the repository:

```ini
[lfs]
    fetchexclude = design/**,videos/**
```

## Override Java Version

Capawesome Cloud auto-detects Java version from the Android Gradle Plugin version:

| Android Gradle Plugin | Java Version |
| --------------------- | ------------ |
| 8.0.0 – 8.7.1        | 17           |
| >= 8.7.2              | 21           |

To override, set `JAVA_VERSION` environment variable to the major version (e.g., `17` or `21`). For one build: `--variable JAVA_VERSION=17` on `apps:builds:create`.

## Web Build Script

Capawesome Cloud determines the web build script in this order:

1. `capawesome:build` script in `package.json` (if defined)
2. `build` script in `package.json`
3. Build fails if neither exists

Use `capawesome:build` for CI-specific build configurations:

```json
{
  "scripts": {
    "build": "ionic build",
    "capawesome:build": "ionic build --prod"
  }
}
```

The `webBuildCommand` in `capawesome.config.json` overrides automatic script detection.

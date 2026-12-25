# CI/CD Integrations for Native Builds

Start native builds from a pipeline outside of Capawesome Cloud: GitHub Actions, GitLab CI/CD, Azure DevOps, or Bitbucket Pipelines.

The build itself always runs on Capawesome Cloud. The pipeline job only starts it, so the job needs no Mac, no Xcode, and no Android SDK.

## Check First: Is an Automation Enough?

If the user only wants a build on every push or tag, create an automation instead. It needs no pipeline file and no stored token. Read `automations.md`.

Use an external pipeline when the build must be a step of an existing pipeline, when it is started by hand or on a schedule in the CI service, or when the repository has no Git connection that supports webhooks.

## Contents

- Shape of Every Pipeline
- GitHub Actions
- GitLab CI/CD
- Azure DevOps
- Bitbucket Pipelines
- Sign, Submit, and Download
- Wait for the Result
- Build the Checked Out Code

## Shape of Every Pipeline

1. **Token**: The user creates an API token at https://console.cloud.capawesome.io/settings/tokens and stores it as a secret of the CI service with the name `CAPAWESOME_TOKEN`. The token is shown only once. Never write it into a file of the repository.
2. **Authentication**: The CLI reads the environment variables `CAPAWESOME_CLOUD_TOKEN` and `CAPAWESOME_TOKEN`. Expose the secret as `CAPAWESOME_TOKEN` in the job. No `login` step is needed then. The form `npx @capawesome/cli login --token "$CAPAWESOME_TOKEN"` also works.
3. **Version**: Pin the CLI version, for example `npx @capawesome/cli@4.30.0`, so that runs are reproducible.
4. **Options**: A pipeline has no terminal. Pass `--app-id`, `--platform`, a source (`--git-ref` or `--path`), and `--yes`. A missing required option ends the command with exit code `1`.

Replace `<APP_ID>` in the examples with the app ID. The app ID is not a secret.

## GitHub Actions

### Official Action

The action [`capawesome-team/cloud-build-action`](https://github.com/capawesome-team/cloud-build-action) starts the build in one step. Check its releases for the newest version tag and pin it.

```yaml
# .github/workflows/native-build.yml
name: Native Build

on:
  workflow_dispatch:
    inputs:
      platform:
        description: "Platform (ios or android)"
        required: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: capawesome-team/cloud-build-action@v0.1.4
        with:
          appId: "<APP_ID>"
          platform: ${{ inputs.platform }}
          gitRef: ${{ github.sha }}
          token: ${{ secrets.CAPAWESOME_TOKEN }}
```

The action has inputs for the build options, among them `type`, `certificate`, `environment`, `destination`, `channel`, and the artifact downloads. It returns the build number and the build URL as outputs. Read the README of the action for the full list before adding an input.

### CLI

```yaml
# .github/workflows/native-build.yml
name: Native Build

on:
  workflow_dispatch:
    inputs:
      platform:
        description: "Platform (android, ios, or web)"
        required: true

jobs:
  build:
    runs-on: ubuntu-latest
    env:
      CAPAWESOME_TOKEN: ${{ secrets.CAPAWESOME_TOKEN }}
    steps:
      - run: |
          npx @capawesome/cli@4.30.0 apps:builds:create \
            --app-id <APP_ID> \
            --platform ${{ inputs.platform }} \
            --git-ref ${{ github.sha }} \
            --yes
```

To build on every push to a branch, replace the `on` block:

```yaml
on:
  push:
    branches:
      - "release/**"
```

## GitLab CI/CD

Store `CAPAWESOME_TOKEN` as a masked CI/CD variable. GitLab passes it to the job as an environment variable.

```yaml
# .gitlab-ci.yml
variables:
  CAPAWESOME_CLI_VERSION: "4.30.0"
  CAPAWESOME_CLOUD_APP_ID: "<APP_ID>"

native-build:
  image: node:24
  rules:
    - if: $CI_PIPELINE_SOURCE == "web"
  script:
    - >
      npx @capawesome/cli@$CAPAWESOME_CLI_VERSION apps:builds:create
      --app-id $CAPAWESOME_CLOUD_APP_ID
      --platform android
      --git-ref $CI_COMMIT_SHA
      --yes
```

## Azure DevOps

Store `CAPAWESOME_TOKEN` as a secret pipeline variable. Azure DevOps does not pass secret variables to scripts on its own, so map it with `env`.

```yaml
# azure-pipelines.yml
trigger: none

pool:
  vmImage: ubuntu-latest

variables:
  CAPAWESOME_CLI_VERSION: "4.30.0"
  CAPAWESOME_CLOUD_APP_ID: "<APP_ID>"

steps:
  - script: >
      npx @capawesome/cli@$(CAPAWESOME_CLI_VERSION) apps:builds:create
      --app-id $(CAPAWESOME_CLOUD_APP_ID)
      --platform ios
      --git-ref $(Build.SourceVersion)
      --yes
    displayName: Create build
    env:
      CAPAWESOME_TOKEN: $(CAPAWESOME_TOKEN)
```

## Bitbucket Pipelines

Store `CAPAWESOME_TOKEN` as a secured repository variable. Bitbucket passes it to the step as an environment variable.

```yaml
# bitbucket-pipelines.yml
image: node:24

pipelines:
  custom:
    native-build:
      - step:
          name: Create native build
          script:
            - CLI=4.30.0
            - APP_ID=<APP_ID>
            - npx @capawesome/cli@$CLI apps:builds:create --app-id $APP_ID --platform android --git-ref $BITBUCKET_COMMIT --yes
```

## Sign, Submit, and Download

Add these options to `apps:builds:create` in any of the pipelines:

- `--type release --certificate "<CERTIFICATE_NAME>"`: a signed Android build. For iOS use `--type app-store`.
- `--environment <ENVIRONMENT_NAME>`: variables and secrets from an environment.
- `--destination "<DESTINATION_NAME>"`: submit the build to a store destination after it succeeds. Add `--release-notes "<TEXT>"` for release notes.
- `--apk ./app.apk`, `--aab ./app.aab`, `--ipa ./app.ipa`: download the artifact into the job.
- `--share --share-expires-in-days 7`: create a public share link. With `--json` the result holds `appBuildShare.webUrl`.

Create the certificate, the environment, and the destination once before the pipeline runs. Read `native-builds.md`, `environments.md`, and `app-store-publishing.md`.

## Wait for the Result

Without `--detached` the command prints the build log, waits for the end, and exits with a code other than `0` when the build fails. The job then fails too. This is the right form for most pipelines.

To read the build ID in a script, add `--json`. The command prints progress lines first and the JSON object last:

```bash
set -o pipefail
OUTPUT=$(mktemp)
npx @capawesome/cli@4.30.0 apps:builds:create \
  --app-id "$APP_ID" \
  --platform android \
  --type release \
  --git-ref main \
  --json \
  --yes | tee "$OUTPUT"
BUILD_ID=$(sed -n '/^{/,$p' "$OUTPUT" | jq -r '.id')
rm "$OUTPUT"
```

`set -o pipefail` keeps the exit code of the CLI. Without it the pipe into `tee` hides a failed build and the job passes.

With `--detached` the command exits with `0` as soon as the build is created, whatever happens later. To get the real result, poll the build:

```bash
while true; do
  STATUS=$(npx @capawesome/cli@4.30.0 apps:builds:get \
    --app-id "$APP_ID" \
    --build-id "$BUILD_ID" \
    --json | jq -r '.job.status')
  case "$STATUS" in
    succeeded) echo "Build succeeded"; break ;;
    failed|canceled|rejected|timed_out) echo "Build $STATUS"; exit 1 ;;
    *) sleep 10 ;;
  esac
done
```

Add `--failure-summary` to `apps:builds:create` (not together with `--detached`) to print an explanation from Capawesome Cloud Assist when the build fails.

## Build the Checked Out Code

When the pipeline has already checked out the repository and no Git connection exists in Capawesome Cloud, upload the folder instead of passing a Git reference. Add a checkout step before the build step and replace `--git-ref <REF>` with `--path .`:

```bash
npx @capawesome/cli@4.30.0 apps:builds:create --app-id <APP_ID> --platform android --type debug --path . --yes
```

The option is experimental. The build shows no Git data in the Console.

Public documentation: https://capawesome.io/docs/cloud/native-builds/integrations.md

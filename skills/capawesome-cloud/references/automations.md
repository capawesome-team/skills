# Automations

An automation starts a build inside Capawesome Cloud when a branch is pushed or a tag is created. Capawesome Cloud listens to the Git repository through a webhook. No pipeline file, no external CI service, and no stored API token are needed.

An automation can also do something after the build: submit it to a store destination, or publish a web build as a live update.

`<APP_ID>` and `<ORGANIZATION_ID>` come from Step 2 and Step 3 of `SKILL.md`.

## Contents

- Automation or External Pipeline
- Prerequisites
- Step 1: Check the Git Repository
- Step 2: Collect the Settings
- Step 3: Create the Automation
- Step 4: Verify the Automation
- Trigger Patterns
- Commit Message Filter and Skip Keywords
- Build Settings
- Submit to a Store Automatically
- Publish a Live Update Automatically
- Change, List, and Delete Automations
- Troubleshooting

## Automation or External Pipeline

| The user wants | Use |
| --- | --- |
| A build on every push to a branch or on every tag, with nothing to maintain in the repository | An automation (this file) |
| A build, then a store submission or a live update, started by a Git event | An automation with a destination or channels (this file) |
| A build as one step of an existing pipeline, for example after tests | An external pipeline. Read `native-build-ci-cd-integrations.md` or `live-update-ci-cd-integrations.md`. |
| A build that is started by hand in the CI service or on a schedule | An external pipeline |
| A repository on a Git (HTTP/S) connection, or no connected repository | An external pipeline. Automations need a webhook. |

When the request is "build my app when I push", choose an automation. Do not create a GitHub Actions workflow or another pipeline file for it.

## Prerequisites

- An app in Capawesome Cloud.
- A Git repository that is connected to the app through a Git connection of the provider GitHub, GitLab, Bitbucket, Azure DevOps, or Gitea. Git (HTTP/S) connections do not support webhooks.
- An organization with an active plan. Every triggered build uses build minutes.
- For a signed build: a signing certificate in the app. For a store submission: a destination in the app.

## Step 1: Check the Git Repository

An automation needs a Git repository that is linked to the app.

- **With the Capawesome MCP server:** the tool `cloud_get_app_repository` shows the repository of the app. If it shows the repository of the project (compare with `git remote get-url origin`), the app is linked and nothing is to do here. If it shows no repository, do the link step below. If it shows another repository, ask the user which one is right.
- **Without the MCP server:** the CLI has no command that shows the repository of an app. Do the link step in every case: Step 2 of `native-builds.md` ("Connect the Git Repository"). The step holds for a new app and for an app that is linked already. `apps:link` sets the repository and the Git connection of the app. A second run for the same repository sets the same link again.

Do not take an earlier build that succeeded as proof of the link. It can be a build from `--path`.

An automation builds the commit that was pushed. It never uses the local folder. Make sure the project builds from the remote repository first: do Step 3 to Step 5 of `native-builds.md` once for the platform with `--git-ref`. Skip this when a build from Git already succeeded. Such a build has a `gitRef` and the `job.status` `succeeded` in `npx @capawesome/cli apps:builds:list --app-id <APP_ID> --json`.

## Step 2: Collect the Settings

Take every value from the request of the user. Ask only for values that the request does not settle.

| Setting | Option | How to decide |
| --- | --- | --- |
| Name | `--name` | Build one from platform and trigger, for example `Android release branches`. Names are unique per app. Upper and lower case do not count. |
| Platform | `--platform` | `android`, `ios`, or `web`. One automation has one platform. Create two automations for Android and iOS. |
| Trigger type | `--trigger-type` | `branch` for pushes to a branch. `tag` for new tags. |
| Trigger patterns | `--trigger-pattern` | See "Trigger Patterns". Without a pattern the automation runs for every branch or every tag. |
| Build type | `--type` | Android: `debug` or `release`. iOS: `simulator`, `development`, `ad-hoc`, `app-store`, or `enterprise`. Always pass it for Android and iOS. Do not pass it for `web`. |
| Certificate | `--certificate` | Needed for every build type except `debug` and `simulator`. Use the name from `apps:certificates:list`. |

Decide the build type in this order. Use the first rule that fits:

1. The user named a build type: use it.
2. The automation gets a store destination (`--destination`): the store needs a signed build. Use `release` for Android and `app-store` for iOS, with the certificate. For a Firebase App Distribution destination on iOS ask the user for `ad-hoc`, `development`, or `enterprise`.
3. The app has no certificate for the platform (`apps:certificates:list --app-id <APP_ID> --platform <PLATFORM> --json` is empty): use `debug` for Android and `simulator` for iOS. These are also the defaults of `apps:builds:create`. Say so in the answer.
4. The app has a certificate and no rule above fits: ask the user. Offer an unsigned test build (`debug` or `simulator`) or a signed build (`release` for Android. For iOS `development`, `ad-hoc`, `app-store`, or `enterprise`) and ask which certificate to use. Do not guess.

A signed type without a certificate fails on every push.

For "a release branch" take the pattern from the naming that the user gives. Do not wait for a branch. An automation can be created before the first matching branch exists on the remote.

- The user named one branch, for example `release`: use that name as the pattern.
- The user named a scheme, for example `release/1.0` or "release branches": use the pattern `release/**`.
- The user gave no naming: look at the branches of the remote with `git ls-remote --heads origin`. A branch named `release` means the pattern `release`. Branches such as `release/1.0` mean the pattern `release/**`.
- The naming is still unclear, for example because no release branch exists yet: pass both patterns, `release` and `release/**`.

## Step 3: Create the Automation

Example: build the Android app on every push to a release branch such as `release/1.0`.

```bash
npx @capawesome/cli apps:automations:create \
  --app-id <APP_ID> \
  --name "Android release branches" \
  --platform android \
  --type debug \
  --trigger-type branch \
  --trigger-pattern "release/**" \
  --json
```

For the unclear case of Step 2, add `--trigger-pattern "release"` as a second pattern.

The command has no `--yes` option. It asks no question when `--app-id`, `--name`, `--trigger-type`, and `--platform` are passed.

Output:

```json
{
  "id": "<AUTOMATION_ID>"
}
```

More examples:

```bash
# Signed Android release build on every push to main
npx @capawesome/cli apps:automations:create \
  --app-id <APP_ID> \
  --name "Android release on main" \
  --platform android \
  --type release \
  --certificate "<CERTIFICATE_NAME>" \
  --trigger-type branch \
  --trigger-pattern "main" \
  --json

# iOS App Store build for every version tag, without pre-release tags
npx @capawesome/cli apps:automations:create \
  --app-id <APP_ID> \
  --name "iOS release tags" \
  --platform ios \
  --type app-store \
  --certificate "<CERTIFICATE_NAME>" \
  --trigger-type tag \
  --trigger-pattern 'v*' \
  --trigger-pattern '!v*-*' \
  --json
```

Put patterns in quotes. Use single quotes for a pattern that starts with `!`.

A new automation is enabled. From now on every matching push starts a build. Tell the user.

When the automation is created, Capawesome Cloud registers a webhook on the Git repository. This can fail, for example because the Git connection has too few rights. The command prints only the ID of the automation, so it does not show whether the webhook was registered. Step 4 shows how to find out.

Manual webhook setup, only when it is needed: the user opens `https://console.cloud.capawesome.io/apps/<APP_ID>/automations`, clicks **Setup**, and adds the shown **Webhook URL** and **Webhook Secret** as a webhook for push events in the settings of the Git provider.

## Step 4: Verify the Automation

Read the automation:

```bash
npx @capawesome/cli apps:automations:get --app-id <APP_ID> --automation-id <AUTOMATION_ID> --json
```

Check these fields: `enabled` is `true`, `platform`, `triggerType`, `triggerPatterns`, and `buildType` hold the values from Step 3. `lastTriggeredAt` is `null` until the first trigger.

This check is all that can be done without a push. An automation cannot be tried in another way: the CLI has no command that starts it by hand. Only a push of a branch or a tag that matches the patterns starts it.

Never push for the test without asking the user. If the user wants no push now, stop here and tell the user what to look at after the first push that matches:

- `lastTriggeredAt` of the automation holds a time. It is the column **Last triggered** on the Automations page.
- A new build is in the list of builds.

After a matching branch push or tag, by the agent with the user's yes or by the user:

1. Read the automation again. `lastTriggeredAt` now holds a time. If it is still `null` a few minutes after a push that matches the patterns and holds no skip keyword, the webhook may be missing. Do the manual webhook setup of Step 3, then push again.
2. List the newest builds and find the new one:

```bash
npx @capawesome/cli apps:builds:list --app-id <APP_ID> --platform android --limit 5 --json
```

3. Follow the build as in Step 5 of `native-builds.md`.

The same data is on `https://console.cloud.capawesome.io/apps/<APP_ID>/automations` (column **Last triggered**) and `https://console.cloud.capawesome.io/apps/<APP_ID>/builds`.

## Trigger Patterns

A pattern is matched against the full name of the branch or tag. An automation can have up to 10 patterns.

| Pattern | Matches |
| --- | --- |
| `main` | The branch `main` and nothing else |
| `v*` | Tags such as `v1.0.0` and `v2.3.4` |
| `release/*` | Branches such as `release/1.0` and `release/2.0` |
| `release/**` | Branches such as `release/1.0` and `release/hotfix/1.0.1` |
| `!v*-*` | Excludes tags such as `v1.0.0-rc.1` |
| `*` | Every branch or tag without a `/` in its name |

Rules:

- `*` matches any characters except `/`.
- `**` matches any characters including `/`.
- A pattern that starts with `!` excludes the names it matches.
- A branch or tag triggers the automation when no exclude pattern matches it and either no other pattern is set or at least one of them matches.
- An automation without a pattern runs for every branch or tag of its trigger type.

## Commit Message Filter and Skip Keywords

`--commit-message-pattern "<PATTERN>"` limits a branch automation to pushes whose head commit message matches the pattern. It works only with `--trigger-type branch`. Read https://capawesome.io/docs/cloud/automations/filter-by-commit-message.md before choosing a pattern.

A push is skipped when the message of its head commit holds one of these keywords. Upper and lower case do not count:

- `[skip ci]`
- `[ci skip]`
- `[skip capawesome]`
- `[capawesome skip]`

Only the newest commit of a push is checked.

## Build Settings

A triggered build takes the same settings as a manual build. All of them are referenced by name.

| Setting | Option | Notes |
| --- | --- | --- |
| Build type | `--type` | See `build-types.md`. |
| Build stack | `--stack` | `macos-sequoia`, `macos-tahoe`, or `macos-golden-gate`. Without it the default build stack of the app is used. See https://capawesome.io/docs/cloud/native-builds/build-stacks.md. |
| Signing certificate | `--certificate` | Android and iOS. |
| Native configuration | `--configuration` | Android and iOS. The default native configuration of the app is not applied to automation builds. Pass it here when it is needed. |
| Environment | `--environment` | Variables and secrets for the build. See `environments.md`. |
| Store destination | `--destination` | Android and iOS. Submits the build after it succeeds. |
| Live Update channels | `--channel` | Web only. Publishes the build after it succeeds. Repeat the option for more channels. |

## Submit to a Store Automatically

1. Create the certificate (Step 7 of `native-builds.md`) and the destination (`app-store-publishing.md`).
2. Create the automation with `--certificate` and `--destination`. Tags are the usual trigger for releases:

```bash
npx @capawesome/cli apps:automations:create \
  --app-id <APP_ID> \
  --name "Android store release" \
  --platform android \
  --type release \
  --certificate "<CERTIFICATE_NAME>" \
  --destination "<DESTINATION_NAME>" \
  --trigger-type tag \
  --trigger-pattern 'v*' \
  --json
```

Limits:

- An automation cannot add release notes. The release notes in the store stay as they are.
- Do not attach an App Store Connect destination that has beta groups. Such a destination needs release notes, so its deployments fail with `No changelog provided`. Submit those builds with `apps:deployments:create` instead.
- The automation ends when the build is submitted. Processing and review by the store come after that.

## Publish a Live Update Automatically

The app must be set up for Live Updates first. See `live-updates.md`.

```bash
npx @capawesome/cli apps:automations:create \
  --app-id <APP_ID> \
  --name "Live update on main" \
  --platform web \
  --trigger-type branch \
  --trigger-pattern "main" \
  --channel <CHANNEL_NAME> \
  --json
```

Every matching push builds the web assets in the cloud and deploys the bundle to the channels. Devices get it at their next update check. Use a versioned channel such as `production-<VERSION_NAME>` so that a bundle only reaches native versions that can run it. With versioned channels the channel name in the automation must be changed after every native release. Do this with `apps:automations:update`.

## Change, List, and Delete Automations

List:

```bash
npx @capawesome/cli apps:automations:list --app-id <APP_ID> --json
```

Change. The automation is selected by its ID. `--name` sets a new name:

```bash
npx @capawesome/cli apps:automations:update \
  --app-id <APP_ID> \
  --automation-id <AUTOMATION_ID> \
  --trigger-pattern "release/**" \
  --environment staging \
  --json
```

`--trigger-pattern` replaces all patterns of the automation. An empty string clears a value: `--environment ""` removes the environment, `--commit-message-pattern ""` removes the commit filter, and `--trigger-pattern ""` removes all patterns.

Delete. This also removes the webhook that the automation registered:

```bash
npx @capawesome/cli apps:automations:delete --app-id <APP_ID> --automation-id <AUTOMATION_ID> --yes
```

Turning an automation off and on without deleting it, and the build history of one automation, are on `https://console.cloud.capawesome.io/apps/<APP_ID>/automations`. The CLI has no option for them.

With the Capawesome MCP server the tools `cloud_create_app_automation`, `cloud_list_app_automations`, `cloud_get_app_automation`, `cloud_update_app_automation`, and `cloud_delete_app_automation` do the same work.

## Troubleshooting

An automation does not start a build. Check in this order:

1. **Pattern**: The pushed branch or tag matches no pattern, or an exclude pattern matches it. `v*` with the trigger type `tag` matches tags, not branches. Read `triggerType` and `triggerPatterns` with `apps:automations:get`.
2. **Skip keyword**: The head commit message holds a skip keyword such as `[skip ci]`.
3. **Commit message pattern**: The head commit message does not match `commitMessagePattern`.
4. **Disabled**: `enabled` is `false`. The user turns it on in the Console.
5. **Webhook**: The webhook was not registered. See the manual setup in Step 3.
6. **Build minutes**: The included build minutes and the spend limit are used up. The user checks the Billing page of the organization.
7. **Repository**: The push went to another repository than the one linked to the app.

A build started and failed: this is a build problem. Read `build-troubleshooting.md`.

Public documentation: https://capawesome.io/docs/cloud/automations.md

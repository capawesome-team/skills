# Premium SDK Setup

This file holds the detail of Step 4 of `SKILL.md`: access to a Capawesome Premium SDK before the install. Use it only for a plugin whose reference file contains this exact line:

```
**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.
```

npm installs the Premium SDKs from the private registry `https://npm.registry.capawesome.io` with a license key. A license key installs only the Premium SDKs that the organization has selected. Where this file says "go on with Step 5 of `SKILL.md`" and another skill sent you here, go back to that skill instead. Rules:

- The license key belongs to the user. Never ask for it in the chat, never run a command that contains it and never write it into a file.
- Never call a Capawesome MCP tool that returns a license key: `cloud_list_license_keys`, `cloud_get_license_key`, `cloud_create_license_key`, `cloud_update_license_key`, `cloud_rotate_license_key`. Their answers hold the key. The user creates and copies the key in the Console.
- If the user pastes a license key into the chat anyway, do not repeat it and do not use it. Tell the user that it is now in the chat history and that an Owner or Admin can rotate it on the License keys page. Then go on with 4.2.
- Never open, search or edit a `.npmrc` file, and never print its content. It can hold tokens. Use only the commands of this file. They print a value that is no secret, or a count.

## 4.1 Check the npm configuration

Run both commands in the project root. The first prints the registry of the scope, or `undefined`. The second prints only the number of token entries for the registry, never the token. `grep` ends with exit code 1 when the count is `0`. That is no error. On Windows run them in Git Bash, not in WSL, which has its own npm configuration.

```bash
npm config get @capawesome-team:registry
npm config list | grep -c "//npm.registry.capawesome.io/:_authToken"
```

| Registry value | Token entries | Result |
| --- | --- | --- |
| `https://npm.registry.capawesome.io` (with or without a trailing `/`) | `1` or more | Configured. Go to 4.3. |
| `https://npm.registry.capawesome.io` (with or without a trailing `/`) | `0` | Not configured. Go to 4.2. |
| `undefined` | any | Not configured. Go to 4.2. |
| Any other URL, for example `https://npm.pkg.github.com/` | any | Ask the user, see below. |

A token entry alone does not make npm configured. npm asks the registry of the scope for a `@capawesome-team` package, so it does not use the token while the scope points to another URL.

If the value is another URL, tell the user the URL and ask one question: "Is this URL a proxy of the Capawesome npm registry, for example JFrog Artifactory? (yes/no)".

- Yes: the proxy holds the license key. Go on with Step 5 of `SKILL.md`.
- No: ask a second question of its own: "The first command of the setup changes the registry of the `@capawesome-team` scope for all projects of your user account. Go on? (yes/no)". Go to 4.2 only on yes. Otherwise stop.

## 4.2 Tell the user the three steps

Send the user these steps and the two commands in one message. Replace `<SDK name>` with the plugin name from the plugin index of `SKILL.md`.

1. **Select the SDK.** Open the **Billing** page of the Capawesome Cloud Console: https://console.cloud.capawesome.io/organizations/_/billing. Choose `<SDK name>` under **Premium SDKs** and click **Save**. Confirm if the Console asks. Owners, Admins and Billing members can do this. Every plan needs this selection, also a plan that includes all Premium SDKs.
2. **Create a license key.** Open the **License keys** page: https://console.cloud.capawesome.io/organizations/_/license-keys. Click **Create license key**, enter a name, accept the End User License Agreement and click **Create**. Copy the key. Only Owners and Admins can create a key. Members can copy an existing one. An existing key works as soon as the selection is saved. No new key is needed.
3. **Configure npm.** The user runs the two commands below in a terminal of their own, outside this chat, with the license key in place of `<YOUR_LICENSE_KEY>`. They work in every shell, also on Windows. The **Setup** button on the License keys page shows the same two commands.

```bash
npm config set @capawesome-team:registry https://npm.registry.capawesome.io
npm config set //npm.registry.capawesome.io/:_authToken <YOUR_LICENSE_KEY>
```

Good to know for the user: an install error with a valid key usually means that the SDK is not selected on the Billing page. The selection needs a Capawesome Cloud plan, see https://capawesome.io/pricing/. Customers with a license from before the Capawesome Cloud plans find their key in their Customer Portal, see https://capawesome.io/docs/cloud/license-keys/setup.md.

Never run the two commands yourself. **Wait** until the user confirms that the steps are done. Then run the check of 4.1 again.

- "Configured": go to 4.3.
- Still not configured: tell the user which of the two values is missing and wait again. If the registry value is still another URL, a `.npmrc` file of the project sets it. Tell the user. Never change that file yourself. If the check fails a second time, ask whether the commands ran on the same computer and user account as this agent. A cloud agent or a container has its own npm configuration.
- The user cannot finish the steps now: stop. Tell the user what is left: the steps of 4.2, then Steps 5 to 9 of `SKILL.md`. Never install the package in another way.

## 4.3 Tell the user about CI and builds in Capawesome Cloud

Tell the user this once and do not wait for an answer: the npm configuration of the user account works only on this computer. A CI pipeline, a build platform or a build in Capawesome Cloud needs its own setup. The guides store the license key as a secret or variable named `CAPAWESOME_NPM_REGISTRY_TOKEN` and show the setup for each platform: https://capawesome.io/docs/cloud/license-keys/integrations.md. Change a pipeline only if the user asks for it, and then follow the guide of that platform.

Then go on with Step 5 of `SKILL.md`. Run the `npm install` line of the reference file yourself, as for any other plugin.

## Install errors

Use the first row that fits.

| npm error | Cause | Fix |
| --- | --- | --- |
| `401 Unauthorized`, and `test -f .npmrc && grep -c '^//npm.registry.capawesome.io/:_authToken' .npmrc` prints `1` or more | The `.npmrc` file of the project has its own token line. It wins over the configuration of the user account. It reads a variable that is not set in this shell, or it holds an old key. | Tell the user and let the user decide. Never change the file yourself. Either the user removes the token line. Then run 4.1 again. Or the user sets the variable and runs the install line of Step 5 in their own terminal. Then check that `package.json` lists the package, skip the install of Step 5 and go on with Step 6. If a pipeline or a build in Capawesome Cloud uses the line, it can move to a separate file, see "Managing multiple environments" in https://capawesome.io/docs/cloud/license-keys/integrations/capawesome-cloud.md. If the user says that the line holds the current key, use the next row. |
| `401 Unauthorized`, "Not authenticated." | The key is wrong, or the organization has not selected any Premium SDK yet. Both cases give the same message. | Ask the user to check the selection on the Billing page and the key on the License keys page. To fix the key, the user runs the second command of 4.2 again. Then run the install again. |
| `403 Forbidden`, "This Premium SDK is not selected for your organization." | The key is valid, but this SDK is not selected. | Ask the user to select the SDK on the Billing page (4.2, step 1). No new key is needed. Then run the install again. |
| Package or version not found | The package name is wrong, or npm did not ask the Capawesome registry. With a perpetual license, the version can also be newer than the 12 months of updates. | Compare the package name with the reference file and repeat 4.1. |

Never retry with another registry, and never run `npm config set` with a license key yourself. If the same error comes back after its fix, stop and show the user the error.

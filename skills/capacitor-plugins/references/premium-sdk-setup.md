# Premium SDK Setup

Set up access to a Capawesome Premium SDK before the install. This file holds the detail of Step 4 of `SKILL.md`.

Use it only for a plugin whose reference file contains this exact line:

```
**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.
```

The Premium SDKs are part of the Capawesome Cloud plans. They are installed from the private npm registry `https://npm.registry.capawesome.io`. Three things must be true, in this order:

1. The organization has **selected** the SDK on the Billing page of the Capawesome Cloud Console.
2. The organization has created a **license key** on the License keys page.
3. npm in this project sends the license key to the registry.

A license key installs only the Premium SDKs that the organization has selected.

Rules for this setup:

- Never run `npm config set` for the registry or the key. It changes the npm configuration of the whole user account, and the key lands in the shell history.
- Never open a `.npmrc` file with a read tool or an edit tool, and never print its content. It can hold tokens. Use only the commands below. They print a value that is no secret, or a count.
- Never ask the user to paste the license key into the chat. Never print it and never write its value into a file.
- Type the single quotes of the commands exactly as shown. In double quotes the shell replaces `${CAPAWESOME_NPM_REGISTRY_TOKEN}` with the key.
- The commands need a POSIX shell such as bash or zsh. On Windows, run them in Git Bash or WSL.

Work through 4.1 to 4.5 in this order. Then go on with Step 5 of `SKILL.md`.

## 4.1 Check the npm configuration

Run both commands in the project root:

```bash
npm config get @capawesome-team:registry
npm config list | grep -c "//npm.registry.capawesome.io/:_authToken"
```

The first command prints the registry of the scope, or `undefined`. The second prints only the number of token entries for the registry, never the token.

| Registry value | Token entries | Result |
| --- | --- | --- |
| `https://npm.registry.capawesome.io` (with or without a trailing `/`) | `1` or more | Configured. |
| `https://npm.registry.capawesome.io` (with or without a trailing `/`) | `0` | Not configured. |
| `undefined` | any | Not configured. |
| Any other URL, for example `https://npm.pkg.github.com/` | any | Not configured. See below. |

Compare the value with `https://npm.registry.capawesome.io`. A value that is merely set does not count. A token entry alone does not make the project configured either. npm asks the registry of the scope for a `@capawesome-team` package, so it does not use the token while the scope points to another URL.

If the value is another URL, do not replace it silently. Tell the user the URL and ask one question: "Is this URL a proxy of the Capawesome npm registry, for example JFrog Artifactory? (yes/no)". If yes, the proxy holds the license key and this project needs no registry change. If no, continue as "Not configured". In 4.3 the project `.npmrc` then overrides that URL for this project.

## 4.2 Tell the user the two steps in the Console

Send the user this information. Replace `<SDK name>` with the plugin name from the plugin index of `SKILL.md`.

1. **Select the SDK.** Open the **Billing** page of the Capawesome Cloud Console: https://console.cloud.capawesome.io/organizations/_/billing. Choose `<SDK name>` under **Premium SDKs** and click **Save**. Owners, Admins and Billing members can do this. Every plan needs this selection, also a plan that includes all Premium SDKs.
2. **Create a license key.** Open the **License keys** page: https://console.cloud.capawesome.io/organizations/_/license-keys. Click **Create license key**, enter a name, accept the End User License Agreement and click **Create**. Copy the key. Only Owners and Admins can create a key. Members can copy an existing one. An existing key works as soon as the selection is saved. No new key is needed.
3. **Good to know.** An install error with a valid key usually means that the SDK is not selected on the Billing page.

The selection needs a Capawesome Cloud plan. Plans and what they include: https://capawesome.io/pricing/. Customers with a license from before the Capawesome Cloud plans find their key in their Customer Portal, see https://capawesome.io/docs/insiders/getting-started/.

Then continue by the result of 4.1:

- "Configured": do not wait for an answer. Go to 4.3.
- The user confirmed a proxy: do not wait for an answer. Go on with Step 5 of `SKILL.md`.
- "Not configured": **wait** until the user confirms that both steps are done. Then go to 4.3.

## 4.3 Check and write the project `.npmrc`

The file is `.npmrc` in the project root, next to `package.json`. Check first whether it exists:

```bash
test -f .npmrc && echo exists || echo missing
```

If it prints `missing`, the **registry count**, the **token count** and the **variable count** are all `0`. Do not run the counts and skip A. Go straight to B.

If it prints `exists`, run the three counts:

```bash
grep -c -x -F '@capawesome-team:registry=https://npm.registry.capawesome.io' .npmrc
grep -c '^//npm.registry.capawesome.io/:_authToken=' .npmrc
grep -c -x -F '//npm.registry.capawesome.io/:_authToken=${CAPAWESOME_NPM_REGISTRY_TOKEN}' .npmrc
```

They print the registry count, the token count and the variable count, in this order. `grep` ends with exit code 1 when a count is `0`. That is no error.

### A. Look for a token that is not in the variable form

Do this only if the token count is higher than the variable count. The file then holds a token line that does not read the key from the variable. It can hold a license key. Do not print the file and do not change that line. Check whether Git ignores the file:

```bash
git check-ignore -q .npmrc && echo ignored || echo not-ignored
```

- `ignored`: tell the user that the project `.npmrc` holds a token and must stay out of Git. Go on with B.
- `not-ignored`: stop. Tell the user that the project `.npmrc` holds a token, and that Git can commit this file or has committed it already. A folder without Git gives the same output. The user can replace the token line with the variable form shown in B, or add `.npmrc` to `.gitignore`. A key that was committed should be rotated on the License keys page. Go on with B only after the user says so.

### B. Add the missing lines

Do this only if the result of 4.1 is "Not configured". With "Configured", add nothing and go to 4.4.

If the registry count is `0`, append the registry line:

```bash
printf '\n%s\n' '@capawesome-team:registry=https://npm.registry.capawesome.io' >> .npmrc
```

If the token count is `0`, append the token line in the variable form:

```bash
printf '\n%s\n' '//npm.registry.capawesome.io/:_authToken=${CAPAWESOME_NPM_REGISTRY_TOKEN}' >> .npmrc
```

Both commands create the file if it does not exist, and neither reads it. A line that comes later in the file wins over an earlier line with the same key. So a `@capawesome-team:registry=` line with another value needs no change.

### C. Check the write

Run the three counts again. The registry count must be `1` or more.

If you appended the token line, the token count and the variable count must both be `1`. If the variable count is `0`, the shell replaced the variable and the file now holds the key. Remove the line and append it again, with single quotes:

```bash
grep -v '^//npm.registry.capawesome.io/:_authToken=' .npmrc > .npmrc.tmp
mv .npmrc.tmp .npmrc
printf '\n%s\n' '//npm.registry.capawesome.io/:_authToken=${CAPAWESOME_NPM_REGISTRY_TOKEN}' >> .npmrc
```

Then run the counts once more.

The two lines hold no secret. npm replaces `${CAPAWESOME_NPM_REGISTRY_TOKEN}` with the value of the environment variable when it runs. Tell the user that these two lines can be committed, and that every developer and every CI job that installs the dependencies then needs the variable. Do not commit the file yourself. Its other lines are unknown to you.

## 4.4 Make the license key available to npm

Take the last variable count of 4.3.

- `0`: the project `.npmrc` does not read the key from the variable. npm has the token from another place, for example from the npm configuration of the user account. Go to 4.5.
- `1` or more: check whether the variable is set in the shell that runs npm. The command prints only `set` or `missing`:

```bash
test -n "$CAPAWESOME_NPM_REGISTRY_TOKEN" && echo set || echo missing
```

If the output is `set`, go to 4.5.

If the output is `missing`, the user must run the install, because a variable that the user sets in another terminal does not reach this shell. Take the `npm install` line from the reference file, with all its packages, and apply the version rules of Step 5 of `SKILL.md` to it. Then ask the user to run these commands in a terminal in the project root, with that line as the last one. `read -s` (bash and zsh) reads the pasted key without showing it and without writing it to the shell history:

```bash
read -s CAPAWESOME_NPM_REGISTRY_TOKEN
export CAPAWESOME_NPM_REGISTRY_TOKEN
npm install <package-name>
```

In PowerShell, the user replaces the first two lines with this one. It works in Windows PowerShell 5.1 and in PowerShell 7:

```powershell
$env:CAPAWESOME_NPM_REGISTRY_TOKEN = [System.Net.NetworkCredential]::new('', (Read-Host -AsSecureString)).Password
```

If the user cannot run the install now, for example because nobody has the license key yet, stop here. Tell the user what is done and what is left: the project `.npmrc` is ready, the commands above are still to run, and after them Steps 6 to 9 of `SKILL.md` follow. Never install the package in another way.

Otherwise **wait** until the user confirms that the install has finished. If the user reports an error, use the table under "Install errors" below. Then check that `package.json` lists the package under `dependencies` and go to 4.5. In Step 5 of `SKILL.md`, skip the `npm install` command, because the package is installed already.

## 4.5 Tell the user how CI gets the key

Tell the user this once. Do not wait for an answer.

If the project `.npmrc` reads the key from `CAPAWESOME_NPM_REGISTRY_TOKEN` (4.3) and is committed, it needs no change in CI. The pipeline only provides the variable: store the license key as a secret named `CAPAWESOME_NPM_REGISTRY_TOKEN` and pass it as an environment variable to the step that installs the dependencies. Example for GitHub Actions:

```yaml
- name: Install dependencies
  run: npm ci
  env:
    CAPAWESOME_NPM_REGISTRY_TOKEN: ${{ secrets.CAPAWESOME_NPM_REGISTRY_TOKEN }}
```

Do not also append the registry lines to `.npmrc` in the pipeline. For builds in Capawesome Cloud, add the key as an environment secret with the same name, see https://capawesome.io/docs/insiders/integrations/capawesome-cloud/ and the `capawesome-cloud` skill.

If the project `.npmrc` does not read the key from the variable (variable count `0` in 4.4), the pipeline has to configure the registry and the key itself. The guides show how: https://capawesome.io/docs/insiders/integrations/.

Change a pipeline only if the user asks for it.

Then go on with Step 5 of `SKILL.md`.

## Install errors

If the install of a Premium SDK fails, read the error of npm:

| npm error | Cause | Fix |
| --- | --- | --- |
| `401 Unauthorized`, "Not authenticated." | The key is wrong, the variable `CAPAWESOME_NPM_REGISTRY_TOKEN` is not set in this shell, or the organization has not selected any Premium SDK yet. All cases give the same message. | Check 4.4 first. Then ask the user to check the selection on the Billing page and the key on the License keys page. |
| `403 Forbidden`, "This Premium SDK is not selected for your organization." | The key is valid, but this SDK is not selected. | Ask the user to select the SDK on the Billing page (4.2, step 1). No new key is needed. Then run the install again. |
| Package or version not found | The package name is wrong, or npm did not ask the Capawesome registry. With a perpetual license, the version can also be newer than the 12 months of updates. | Compare the package name with the reference file and repeat 4.1. |

Never retry with another registry and never fall back to `npm config set`.

The same `401` on another machine or in CI means that the variable `CAPAWESOME_NPM_REGISTRY_TOKEN` is not set there. See 4.4 and 4.5.

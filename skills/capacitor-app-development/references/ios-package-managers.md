# iOS Package Managers

Capacitor supports two dependency managers for iOS: Swift Package Manager (SPM) and CocoaPods. A project uses exactly one of them.

| | SPM | CocoaPods |
| --- | --- | --- |
| Default for new iOS projects | Capacitor 8 | Capacitor 7 and earlier |
| Available since | Capacitor 6 | Always |
| Marker file | `ios/App/CapApp-SPM/Package.swift` | `ios/App/Podfile` |
| Project to open | `ios/App/App.xcodeproj` | `ios/App/App.xcworkspace` |
| Extra tooling | None | CocoaPods (Ruby) |

## Detect the Package Manager

```bash
ls ios/App/CapApp-SPM/Package.swift
ls ios/App/Podfile
```

- The first file exists: the project uses SPM.
- The second file exists: the project uses CocoaPods.

## Swift Package Manager (SPM)

SPM is Apple's package manager and is integrated into Xcode. It is the default for new projects since Capacitor 8 and the recommended dependency manager.

### How It Works

A Capacitor SPM project contains a base package, `ios/App/CapApp-SPM`, that references all dependencies of the project. The Capacitor CLI modifies this package when plugins are synced. **Do not edit the contents of `ios/App/CapApp-SPM/`.** The CLI can and will change them.

### Create an SPM Project

```bash
npm install @capacitor/ios@8
npx cap add ios
```

The version after `@` is the major version of `@capacitor/core` in `package.json`. On Capacitor 8 this creates an SPM project. On Capacitor 6 and 7, install `@capacitor/ios@6` or `@capacitor/ios@7` and pass the option explicitly: `npx cap add ios --packagemanager SPM`.

### Adding Dependencies with SPM

Capacitor plugins that support SPM are added when running `npx cap sync`:

```bash
npm install @capacitor/app@8
npx cap sync
```

The example is for Capacitor 8. Pin an official plugin to the Capacitor version of the project.

If a plugin does not support SPM, `npx cap sync` shows a warning about the incompatible plugin.

Options for single packages are set in the Capacitor configuration file under `experimental.ios.spm` (`swiftToolsVersion`, `packageTraits`, `packageOptions`). See `references/app-configuration.md`. Add them only when a plugin's documentation asks for them.

### Advantages

- No additional tooling required (built into Xcode).
- No `Podfile` or `Podfile.lock` to maintain.
- No `pod install` step required.

### Limitations

- Not all Capacitor plugins support SPM yet. Check the plugin's documentation.
- Some third-party native SDKs only distribute via CocoaPods.

## CocoaPods

CocoaPods was the default iOS dependency manager in Capacitor 7 and earlier. Capacitor 8 still supports it.

### Create a CocoaPods Project With Capacitor 8

```bash
npm install @capacitor/ios@8
npx cap add ios --packagemanager CocoaPods
```

### Installation

Check whether CocoaPods is installed with `pod --version`. If it is missing, ask the user before installing software on the machine. The Capacitor documentation gives two ways:

```bash
brew install cocoapods
```

Or with Ruby Gem:

```bash
sudo gem install cocoapods
```

### Adding Dependencies with CocoaPods

Dependencies are declared in `ios/App/Podfile`. Capacitor plugins are added automatically when running `npx cap sync`.

After any manual change to `Podfile`:

```bash
cd ios/App && pod install
```

Always open the `.xcworkspace` file (not `.xcodeproj`) when using CocoaPods:

```bash
npx cap open ios
# This opens the .xcworkspace automatically
```

In CI, use `npx cap sync ios --deployment`. It keeps `Podfile.lock` and runs `pod install --deployment`.

### Common Issues

- **`pod install` fails with version conflicts**: Run `pod repo update` to refresh the local spec repository, then retry.
- **`pod install` hangs**: The CDN source may be slow. Add `source 'https://cdn.cocoapods.org/'` at the top of the `Podfile`.
- **Missing pods after `npx cap sync`**: Run `cd ios/App && pod install` manually.

## Migrating from CocoaPods to SPM

Use the **`capacitor-app-spm-migration`** skill. It performs the migration step by step without the interactive `npx cap spm-migration-assistant` command.

Background from the Capacitor documentation:

- If the Xcode project was never changed by hand, the simplest way is to delete the `ios` directory and run `npx cap add ios --packagemanager SPM`.
- `npx cap spm-migration-assistant` runs `pod deintegrate`, deletes the `Podfile`, `App.xcworkspace` and `Podfile.lock`, creates the `CapApp-SPM` directory, generates a `Package.swift` from the plugins and adds a `debug.xcconfig`. Two manual steps in Xcode are still required after it.

Requirements for migration:
- All Capacitor plugins used in the project must support SPM.
- Third-party native SDKs must be available via SPM.

If any dependency does not support SPM, continue using CocoaPods.

## Checking Plugin SPM Support

To verify whether a plugin supports SPM, check for a `Package.swift` file in the root of the plugin package:

```bash
ls node_modules/<plugin-package>/Package.swift
```

Plugins distributed via the `@capacitor/*`, `@capawesome/*`, `@capawesome-team/*`, and `@capacitor-firebase/*` namespaces generally support SPM for their latest major versions.

For adding SPM support to custom Capacitor plugins, use the `capacitor-plugin-spm-support` skill.

## SPM Troubleshooting

- **Package resolution fails after adding plugins**: Ask the user to reset the package caches in Xcode (File > Packages > Reset Package Caches). Then run `npx cap sync ios`.
- **Package identity collision or target name conflict between two plugins**: Use `packageOptions` with `symlink: true` or `moduleAliases` for the plugin, as its documentation describes. This needs Capacitor CLI 8.4.0 or later.

See `references/troubleshooting-ios.md` for more.

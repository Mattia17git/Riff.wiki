# Building from source

You don't need a Mac. GitHub Actions builds everything.

## Workflows

| Workflow | Starts when | What it does | Time |
|:--|:--|:--|:--|
| **Build apps** | You change either app, or by hand | Builds the IPA and the APK in parallel, publishes one release, then the install page | About 10 minutes |
| **Publish install page** | You change only the page, or by hand | Republishes the page using the latest release | About 1 minute |

Changes to README files and the wiki start nothing.

## What Build IPA does

1. Runs on a `macos-26` runner with the latest stable Xcode.
2. Generates `Riff.xcodeproj` from `project.yml` with XcodeGen.
3. Builds an unsigned Release app and packs it into `Riff-x.y.z-N.ipa`.
4. If signing secrets are set, signs a second IPA for direct install.
5. Publishes a GitHub release tagged `vx.y.z-N`.
6. Builds the install page with `.github/scripts/site.py` and publishes it to GitHub Pages.

## Repository settings

- **Pages**: Settings → Pages → Source: **GitHub Actions**. Needed once for the install page.
- **Secrets** (Settings → Secrets and variables → Actions):

| Secret | Required | Use |
|:--|:--:|:--|
| `SPOTIFY_CLIENT_ID` | No | Ships your Spotify Client ID in both apps |
| `ANDROID_KEYSTORE` | Recommended | Base64 of the Android signing key, so APKs can update each other |
| `ANDROID_KEYSTORE_PASSWORD` | With the key | Its password |
| `ANDROID_KEY_ALIAS` | With the key | The key alias |
| `IOS_CERTIFICATE_P12` | No | Direct install, see [Direct install signing](Direct-Install-Signing) |
| `IOS_CERTIFICATE_PASSWORD` | No | Same |
| `IOS_PROVISIONING_PROFILE` | No | Same |

## Android

The Android app is in `android/`, written in Kotlin with Jetpack Compose and Material 3. It reads the same translations and songbook as the iPhone app. Open the folder in Android Studio or run `gradle :app:assembleDebug` with JDK 17.

## On a Mac

```bash
brew install xcodegen
xcodegen generate
open Riff.xcodeproj
```

Xcode 26 or later. The deployment target is iOS 17.

## Version numbers

The version (`1.0.0`) is `MARKETING_VERSION` in `project.yml`. The build number is the GitHub Actions run number, set during the build.

## Project layout

```
Riff
├── App            entry point, tab bar
├── Components     chord diagrams, fretboard, shared views
├── Core
│   ├── Audio      tuner, synth, metronome, song analyzer, preview player
│   ├── Localization
│   ├── Music      chords, voicings, tunings, keys, arranger, songbook
│   ├── Services   Spotify, lyrics, catalog, library, updates
│   ├── Settings
│   └── Theme
├── Features       one folder per screen
└── Resources      assets, Info.plist, 12 localizations
```

## If a build fails

Open the failed run in the Actions tab. Errors like "Too many retries" or "No artifacts named github-pages" come from GitHub's servers: run the workflow again. For compile errors, the "Build app" step shows the file and line.

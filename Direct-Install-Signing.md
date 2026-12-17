# Direct install signing

iOS shows its own "Install Riff?" prompt only for apps signed by Apple. Unsigned builds work through AltStore, SideStore and TrollStore, which sign them on your phone. For the native prompt you need a paid [Apple Developer Program](https://developer.apple.com/programs/) account.

With Ad Hoc signing the app installs only on devices registered in that account, up to 100 iPhones per year.

## 1. In the Apple Developer portal

1. **Identifiers**: create an App ID with the bundle identifier `app.riff.guitar`.
2. **Devices**: register the UDID of every iPhone that will install Riff.
3. **Certificates**: create an **Apple Distribution** certificate and download it.
4. **Profiles**: create an **Ad Hoc** profile for `app.riff.guitar` with that certificate and those devices, then download the `.mobileprovision` file.

## 2. Export the certificate

On a Mac, open the certificate in Keychain Access, right-click it and choose **Export** as `.p12` with a password.

## 3. Add the secrets

Turn both files into base64. On Windows:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("C:\path\to\certificate.p12")) | Set-Clipboard
```

Then in the repository, Settings → Secrets and variables → Actions, add:

| Secret | Value |
|:--|:--|
| `IOS_CERTIFICATE_P12` | Base64 of the `.p12` |
| `IOS_CERTIFICATE_PASSWORD` | Its password |
| `IOS_PROVISIONING_PROFILE` | Base64 of the `.mobileprovision` |

## 4. Build

Run **Build IPA** again. The release gets a second file, `Riff-signed-…ipa`, and the install page shows an **Install** button at the top.

## Adding a device later

Register it in the portal, edit the Ad Hoc profile to include it, download it again, update `IOS_PROVISIONING_PROFILE` and run a new build.

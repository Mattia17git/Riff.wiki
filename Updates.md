# Updates

Every change to the app builds a new version. Its build number is the GitHub Actions run number, so a higher number is always newer.

## Inside Riff

Riff checks GitHub for a newer build at most every 4 hours. When it finds one it shows a sheet with the version, what changed and a button for each installer on your phone:

- **Update with AltStore**, **Update with SideStore** or **Update with TrollStore** if that app is installed
- **Install now** on signed builds
- **Open download page** in every case

**Not now** hides that version until the next one comes out.

You can turn the automatic check off in **Settings → Updates**, and check by hand from the same place.

## In AltStore and SideStore

If you added Riff through the source on the install page, new versions also appear in the AltStore or SideStore updates list. The source is at:

```
https://mattia17git.github.io/Riff/apps.json
```

## What stays after an update

Your settings, favorites, history and Spotify login stay as they are, because the app keeps the same bundle identifier.

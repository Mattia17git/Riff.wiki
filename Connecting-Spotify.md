# Connecting Spotify

Spotify is optional. Without it Riff still searches songs, shows chords, capo, tuning and lyrics, and the tuner, chord library and metronome work as usual.

## What Spotify adds

- What you are playing right now, at the top of **Discover**
- Your top tracks, recently played and liked songs
- **Play on Spotify** from the song screen (needs Premium)
- Lyrics that follow your playback line by line

## Who can connect

Spotify only lets an app's owner and up to 5 users added by hand log in through an app on the Personal tier. If you got Riff from someone else, ask them to add your Spotify email in their dashboard under **User Management**.

Opening this to everyone needs Spotify's Business tier, which requires a registered company and Spotify's approval.

## Using your own Client ID

If you build Riff yourself, or want to use your own Spotify account without asking anyone:

1. Open the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) and create an app with **Web API** enabled.
2. Add the Redirect URI `riff://callback`.
3. Copy the **Client ID**. You don't need the Client secret: Riff signs in with PKCE.
4. In Riff go to **Settings → Spotify → Spotify Client ID** and paste it.
5. Under **User Management** add every Spotify account that will use the app.

The app owner needs Spotify Premium.

To ship your Client ID inside every build, save it as a repository secret named `SPOTIFY_CLIENT_ID`. See [Building from source](Building-from-Source).

## Common errors

| Message | What to do |
|:--|:--|
| Spotify did not accept the login | Check the Client ID and that the Redirect URI is exactly `riff://callback` |
| Open Spotify on any device, then try again | Start playing anything in the Spotify app, then tap Play again |
| Playback control needs Spotify Premium | Riff opens the song in the Spotify app instead |
| Your Spotify session expired | Connect again from Settings |

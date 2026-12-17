# Verified songbook

Some popular songs come with chord sheets written by hand. When you open one of them, Riff uses the sheet instead of [detection](How-Chord-Detection-Works), and shows a **Verified chords** badge.

A song matches when its title and artist match the sheet. Tags like "Remastered" are ignored.

## Songs included

Wonderwall, Let It Be, Knockin' on Heaven's Door, Hotel California, Wish You Were Here, Perfect, Zombie, Stand by Me, Sweet Home Alabama, Good Riddance (Time of Your Life), Brown Eyed Girl, Hallelujah, Someone Like You, Viva la Vida, Creep, Smells Like Teen Spirit, Wake Me Up, Counting Stars, Hey There Delilah, I'm Yours, Shape of You, Someone You Loved, Blinding Lights, Wonderful Tonight.

## Adding a song

Sheets live in [`Riff/Resources/Shared/songbook.json`](https://github.com/Mattia17git/Riff/blob/main/Riff/Resources/Shared/songbook.json), shared by the iPhone and the Android app. Add an entry like this:

```json
{
  "title": "Let It Be",
  "artist": "The Beatles",
  "capo": 0,
  "tempo": 72,
  "key": "C",
  "sections": [
    { "name": "verse", "chords": "C G Am F C G F C" },
    { "name": "chorus", "chords": "Am G F C C G F C" }
  ]
}
```

| Field | What to put |
|:--|:--|
| `title`, `artist` | As they appear on Spotify |
| `capo` | The capo fret of the usual arrangement, 0 for none |
| `tempo` | BPM |
| `key` | The key as it sounds, like `C`, `F#m`, `G#` |
| `sections` | Pairs of section name and chords separated by spaces |

Section names: `intro`, `verse`, `prechorus`, `chorus`, `bridge`.

Write chords as **shapes**, the way you finger them with the capo on. Riff adds the capo to get the real key.

Supported chord names: `C`, `Cm`, `C7`, `Cmaj7`, `Cm7`, `Csus2`, `Csus4`, `Cdim`, `Caug`, `C5`, with `#` or `b` after the root (`F#m`, `Bb5`).

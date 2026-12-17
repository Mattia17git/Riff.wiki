# How chord detection works

For songs that are not in the [verified songbook](Verified-Songbook), Riff works out the chords itself. Everything runs on the iPhone. No audio is uploaded.

## 1. Find the right recording

Riff searches the iTunes catalog for a 30-second preview of the song. The result has to match both the title and the artist. Karaoke, cover, live, remix, acoustic and instrumental versions are skipped unless the song you opened is one of those, because they are often in a different key.

## 2. Clean up the audio

The preview is mixed to mono and brought down to about 11 kHz with a proper low-pass filter, so cymbals and hi-hats don't fold back into the range where the notes are.

## 3. Find the tuning

Many recordings are not exactly at A = 440 Hz. Riff looks at where the strongest notes fall compared to the standard pitches and measures the offset in cents. Without this step, a song 40 cents off reads as the wrong chords.

## 4. Read the notes

An FFT with an 8192-sample window turns each slice of audio into a spectrum. Riff keeps only the real peaks, not the noise between them, and sorts them into the 12 note names twice: once for the bass (below 250 Hz) and once for the rest. A short median filter removes drum hits.

## 5. Match chords

Every slice is compared with the 24 major and minor chords. The bass decides between chords that share notes, like C and Am. A Viterbi pass then picks the most likely sequence, so a chord has to last a moment before Riff switches to the next one.

## 6. Find the key

Riff looks at which chords appear, how long they last, which chord the song resolves to (G to C, E to Am and so on) and which chord it starts on. Then it runs the chord pass again with a small preference for chords that belong to that key.

## 7. Tempo

The tempo comes from how often the sound gets louder (onsets), measured with an autocorrelation.

## Limits

- Only 30 seconds of the song are analyzed, usually a chorus.
- Only major and minor chords are detected, not 7ths or sus chords.
- Songs without a preview in the catalog can't be analyzed. Lyrics and the tuner still work.

If a song comes out wrong, it is a good candidate for the [verified songbook](Verified-Songbook).

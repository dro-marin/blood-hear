<img src="assets/logo.svg" width="160" alt="Blood Hear logo: a steel robot ear dripping blood">

# Blood Hear

Finds what is broken in the sound of a song or film, and says when. Pops, dropouts, a dead side, distortion,
muffled or boomy sound, stops and ticks that miss their time. It also compares a remake with the original
and says what is different.

It measures. No AI model, no account, no upload, no cost. The same file always gives the same answer.
Written in [Blood](https://blood-lang.org).

## Get it

You need [Blood](https://blood-lang.org) 0.0.26 and, for anything that isn't a WAV, [ffmpeg](https://ffmpeg.org).

```bash
git clone https://github.com/dro-marin/blood-hear
cd blood-hear
blood build --release -o blood-hear
```

## Check a film or song

```bash
ffmpeg -i film.mp4 -ac 2 film.wav
blood-hear film.wav --stop 27.6-33.0 --tick 0.6
```

- `--stop FROM-TO`: the music stops here on purpose. Repeat it for more stops.
- `--tick SECONDS`: soft ticks this far apart, counted from the start.
- `--numbers`: also print what was measured.

Exit status: 0 nothing measured, 1 something to read, 2 could not check. Anything it could not judge is
printed as `not checked`, never as clean.

It finds pops, crackle, dropouts, sound cut off before the end, a lost side, distortion, muffled or boomy
sound, music that does not stop or returns at the wrong time, and ticks that are missing, off, too loud or
harsh. Ticks can only be judged where the music stops.

## Compare with a reference

```bash
blood-hear compare reference.wav mine.wav
```

Says what differs, when and by how much: level, start, tone, louder or quieter ranges, timing, gaps, a cut
or extra ending, pitch, stereo and new pops. `distance` is the mean difference in dB; 0 is the same sound.
Use it in a loop: render, compare, fix the first line, render again. Silent or very short sounds exit 2.

## Use it with an AI agent

Most coding agents can't hear what they make. Add this to your agent's instructions:

```text
Before you say a song or film is finished, run `blood-hear FILE.wav`. Fix or explain every line.
When you remake a sound, run `blood-hear compare REFERENCE.wav YOURS.wav`, fix the first line, render
again, and repeat. Exit 2 means it was not checked: say so.
```

## How well it works

Tested 2026-12-30 with this version, on short clips of generated music saved as AAC and turned back into WAV.
The fault was planted by us. A catch only counts when it names the right kind of fault.

| Test | Caught | False alarms |
|---|---:|---:|
| 10 new songs, 12 kinds of fault, plus a clean copy of each | 119 of 120 | 0 of 120 clean clips |
| The same songs with much smaller faults | 80 of 120 | not tested |

The tool was told when the music was meant to stop and how far apart the ticks were. The one miss was a dropout
it reported as a pop. In the harder test it caught none of these: ticks three times too loud, ticks 50 ms off,
and a mild bass boost. It caught 3 of 10 slightly harsh ticks and 7 of 10 small pops. It found all of the other
seven kinds, 10 of 10 each (two of those, missing ticks and music that never stops, can't be made smaller).

Speed: a 4-minute song takes 0.62 s to check and 7.3 s to compare (Apple M4, median of 15 and 5 runs, machine busy
with other work).

## Limits

- "No measured faults" does not mean it sounds good. It has no taste.
- WAV at 44.1 kHz or 48 kHz. Convert everything else first, as above.
- Made for whole songs and films. Single instruments can read `muffled`, a plain square wave `distorted`,
  and chopped drums or a deliberate break `dropout`. A sharp sampled hit can read as a pop: on 40 songs it
  had not seen, 6 had a pop or gap to look at. Listen to each line before you change anything.
- `muffled` and `boomy` judge the whole sound. A few bad seconds inside a longer song need `compare` with the
  original: songs go dull or heavy on purpose, so we tried to catch it alone and got 95 false alarms on 120 clean clips.
- Light clipping is often missed. Heavy clipping is found when it lasts a fifth of a second or more.
- Bare saw or square bass can read as crackle, and hard panning as a side going silent.
- `compare` can call a short one-sided silence `timing`.
- `compare` looks for a late start of up to half a second and pitch slides of up to 120 cents. Swapped
  sides are only seen when the sides differ by more than 4 dB.

`blood-hear score LIST.tsv` runs a test list: file, planted fault (or `clean`), flags, separated by tabs. It exits 1 when any
answer is wrong.

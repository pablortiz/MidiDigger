# MIDI Digger

## Your MIDI collection, playing as a band inside LUNA — and you can *see* it.

You have thousands of MIDI files on your drive. How many do you actually use?

MIDI Digger goes through **all of them** and finds the parts that fit what you are making — the
bassline under your chords, the drums for your groove, the pad that sits on your progression —
and drops them into your loop, **in your key, in time, in one click**. Then it shows you your music
playing, instrument by instrument, in 3D.

**[▶ Install it free](https://github.com/pablortiz/MidiDigger/releases/latest)** · **[Get a licence](https://pablotab2.gumroad.com/l/gufosk?utm_source=readme&utm_medium=github&utm_content=top)** ·
free to explore your library; the loop tools free for 7 days, then one payment.

![Keys: your loop as a river over a piano keyboard, each instrument over the keys it takes, the program still moving behind it](https://raw.githubusercontent.com/pablortiz/MidiDigger/main/docs/gallery/g-keys-glass-loop-front.png)

## New in 1.2.6

- **✦ Scope** — your loop and your songs as 3D graphics drawn on your graphics card: **🎹 Keys**,
  **▥ Bars** and **≋ Waves**, one row per instrument. Fill the whole window with it, turn it all the
  way round, pick a background — even **Glass**, with your loop moving behind it.
- **✎ Pad editor** — double-click any pad and edit its notes, heard as you edit.
- **🔄 Rotate by phrases**, **⚖ Even velocities**, and a tidier loop toolbar.

## From a folder of MIDI files to a loop in three steps

1. **Point it at your MIDI folder.** It analyses every song once: key, chords, groove, and the
   loops each instrument plays. Your files never leave your computer.
2. **Start a loop with any part you like.** Search Parts ("funk bass", "arpeggio", "snare roll"…),
   hear it, drag it in.
3. **Press ✨ Fill.** It searches your whole library for the drums, bass, chords or melody that go
   with what is playing — same harmony, same groove — and puts the best one in. Not the one?
   **▶▶** plays the alternatives in time with your loop until one clicks.

![Fill: the best fragments of your library for the bars you chose, each with its MIDI grid](https://raw.githubusercontent.com/pablortiz/MidiDigger/main/docs/program/p-loop-fill.png)

## Why it is different

- **It is your music, not stock loops.** Real parts played in thousands of real songs: a palette
  nobody else has, and no sample packs to buy.
- **It knows what fits.** Every fragment is scored against what is playing — harmony, rhythm,
  dynamics, the roles of the instruments — with weights learned from 3,000 songs. Green fits,
  amber may work, red clashes. ([How it decides](https://github.com/pablortiz/MidiDigger/blob/main/docs/how-it-works.md))
- **🔄 Rotate: a loop that keeps writing itself.** While it plays, one instrument at a time gets
  a new part that fits the others — phrase by phrase, where the harmony turns. Stop it when you
  hear the one.
- **You see what you hear.** The Scope shows each instrument where it sounds — and where two of
  them **clash on the same keys**, it burns white-red. No other MIDI tool shows you that.
- **Straight into your session.** Send the loop to LUNA as MIDI tracks or as rendered audio, at
  your session's tempo, or export a MIDI file for any DAW.

![Parts: fragments of your library ranked by how well they fit what is playing](https://raw.githubusercontent.com/pablortiz/MidiDigger/main/docs/program/p-parts.png)

## ✦ See your music

Every instrument in its own row, in the colours the MIDI grids give notes — one per octave, drums
in amber — moving with the sound:

| 🎹 Keys | ▥ Bars | ≋ Waves |
|---|---|---|
| ![Keys](https://raw.githubusercontent.com/pablortiz/MidiDigger/main/docs/gallery/g-keys-night-song-front.png) | ![Bars](https://raw.githubusercontent.com/pablortiz/MidiDigger/main/docs/gallery/g-bars-synthwave-song-front.png) | ![Waves](https://raw.githubusercontent.com/pablortiz/MidiDigger/main/docs/gallery/g-waves-glass-song-front.png) |
| A river over a piano keyboard: each instrument rises over the keys it takes, its notes and harmonics; the notes playing light their keys. | Each instrument's spectrum, low to high, like the classic OpenGL analyzers. | Each instrument's wave, its last waves trailing away behind it. |

**[More pictures](https://github.com/pablortiz/MidiDigger/tree/main/docs/gallery)** — every view on
every background, straight on and turned.

## ✎ Edit any pad

Double-click a pad for a small MIDI grid: move, stretch, copy, step input, the loop's key as a guide,
drum lanes, velocity — and **Insert** a pattern as a new layer or as a groove over what is there.
**▶ Only this** plays just that fragment, and every change is heard at once.

![The pad editor: a fragment's notes, ready to edit](https://raw.githubusercontent.com/pablortiz/MidiDigger/main/docs/program/p-editor.png)

## Made for

- **Producers and songwriters** sitting on big MIDI libraries who want a fast starting point: a
  groove, a bassline, a progression — then shape it.
- **Beatmakers** who want variations: Rotate and ▶▶ turn one loop into dozens of versions.
- **Anyone curious about how parts fit together**: hear — and now see — why a bassline works under
  a chord, or why one drum groove pushes and another drags.

## And more

- **🎯 Fit to session**: ranks your whole library against the tracks already in your LUNA
  session.
- **Fill several zones at once**: Ctrl + click pads anywhere; Fill completes them, the base first.
- **Arrange**: lays your loop out as a build-up, a breakdown, an arc…
- **Follow a song**: **📍 Locate** shows where a pad comes from; **⇥ Continue** carries on with the
  bars that follow in that song; **Explore** opens its whole track under the loop.
- **Copy between loops**, favourites in your own collections, and a piano to hear each sound.

![Fill with nothing selected: the instruments that would fit the loop](https://raw.githubusercontent.com/pablortiz/MidiDigger/main/docs/program/p-instruments.png)

## A tour of MIDI Digger

| | |
|---|---|
| ![Files](https://raw.githubusercontent.com/pablortiz/MidiDigger/main/docs/program/p-files-song.png) | ![The loop playing](https://raw.githubusercontent.com/pablortiz/MidiDigger/main/docs/program/p-loop-playing.png) |
| **Files** — your library, a song open with every track, ready to hear or take bars from. | **The loop** — rows of pads from different songs, in one key and one tempo, the Scope under it. |
| ![Summary](https://raw.githubusercontent.com/pablortiz/MidiDigger/main/docs/program/p-summary.png) | ![Explore](https://raw.githubusercontent.com/pablortiz/MidiDigger/main/docs/program/p-explore.png) |
| **Summary** — which instruments your library can add to this loop, and how many fragments fit. | **Explore** — a whole song under the loop: zoom, scroll, pick the bars you want. |
| ![Choose row sound](https://raw.githubusercontent.com/pablortiz/MidiDigger/main/docs/program/p-sound.png) | ![LUNA Export](https://raw.githubusercontent.com/pablortiz/MidiDigger/main/docs/program/p-luna-export.png) |
| **Each row's sound** — the default, a SoundFont preset, or a LUNA instrument track. | **To LUNA** — new tracks with sound or MIDI, in one click. |
| ![Favourites](https://raw.githubusercontent.com/pablortiz/MidiDigger/main/docs/program/p-favorites.png) | ![Data](https://raw.githubusercontent.com/pablortiz/MidiDigger/main/docs/program/p-data.png) |
| **Favourites** — your best finds, in collections of your own. | **Data** — everything it analysed, file by file and part by part. |
| ![Backgrounds](https://raw.githubusercontent.com/pablortiz/MidiDigger/main/docs/shots/scope-backdrops.png) | ![Turned](https://raw.githubusercontent.com/pablortiz/MidiDigger/main/docs/shots/bars-turned.png) |
| **Backgrounds** — Night, Black, Studio grey, Synthwave, Ocean, Ember, Forest, Glass. | **Turn it** — all the way round, from above, from below, closer. |

## Free and paid

| | |
|---|---|
| **Free, always** | Browse and analyse your library, search parts, preview, favourites, send parts to LUNA |
| **Free for 7 days, then a licence** | The loops: New loop, Fill, Rotate, Arrange, Summary, playlists, Locate and Continue, Fit to session over a loop |

No account and no card for the trial: install it, and the 7 days start the first time you open it.

**[Get a licence on Gumroad](https://pablotab2.gumroad.com/l/gufosk?utm_source=readme&utm_medium=github&utm_content=bottom)** — one payment, up to
3 of your computers, every update of version 1 included. MIDI Digger ships **no MIDI files**: it
brings your own library to life.

## Install

1. Install it from LUNA's **Discover**, or download `MIDI-Digger.lunaaddon` from the
   [latest release](https://github.com/pablortiz/MidiDigger/releases/latest) and double-click it.
2. Open LUNA → **Add Ons → MIDI Digger**.
3. Choose your MIDI folder and press **Analyse** (all of it, or a range of its folders).

Requires LUNA 3.1.1 or later (tested on Windows). The Scope uses WebGL 2, which any recent
graphics card has.

**What goes online.** Nothing about your music, your files or you. The licence key is checked with
Gumroad when you enter it, and again about once a week when there is a connection; without one,
MIDI Digger keeps working. Once a day it also asks GitHub whether there is a new version and
elper.es whether there is an offer. Since LUNA 3.1.2, LUNA asks you to allow these three servers
(api.gumroad.com, api.github.com, elper.es) when you install MIDI Digger; you can change it in
**Settings → Add Ons → Servers**. Allow api.gumroad.com to activate a licence.

**Updating.** Since LUNA 3.1.2 an update starts the add-on with a clean slate, but MIDI Digger
keeps your licence, trial and library folder in LUNA's preferences: no need to enter your key again.

## Support

Something not working, a problem with your licence key, or a question? Write to
**[pot@elper.es](mailto:pot@elper.es?subject=MIDI%20Digger)**. Say which version you have (it is in
the title bar of MIDI Digger's window) and what you were doing. MIDI Digger is made by one
independent developer: every message is read.

## Licence

© 2026 elper.es (Pablo Ortiz). All rights reserved. See
[LICENSE.txt](https://github.com/pablortiz/MidiDigger/blob/main/LICENSE.txt) and
[THIRD-PARTY-NOTICES.txt](https://github.com/pablortiz/MidiDigger/blob/main/THIRD-PARTY-NOTICES.txt).
MIDI Digger is not made, tested or endorsed by Universal Audio, Inc. MIDI Digger is closed
source: this repository holds its documentation and releases.

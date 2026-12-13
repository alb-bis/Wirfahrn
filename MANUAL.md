# Wirfahrn: key-by-key manual

Firmware for the M-VAVE FM-1 (a fork of Nachtfahrt). This manual lists what every key does, press by press.
Its author has not listened to it or tried it on an FM-1: what follows is what the code does.

## The four layers and the keyboard

- Layers: **Drone** (the chords), **Seq** (Sequence), **Seq 2** (Sequence 2), **Lead**, plus the **Atmosphere** (noise).
- The keyboard is chromatic (the first key is F). It plays the Lead, up to 6 notes in "single".
- Each layer has its own level (SELECT on its pages) and its own mute (PERFORM, or the Lines page).
- Removing a mute does not act at once: the layer comes back **at the start of the next bar**, the sequences from step one.
  Setting a mute stops the layer at once.
- Pieces start with Seq and Seq 2 stopped: start them from GLO (Lines page) or from PERFORM.

## The big knobs

| Knob | What it does |
|---|---|
| PRESETS | Chooses the piece (a menu: stay still for 1.5 s to select) |
| ALGORITHM | HOME: the mode (scale) of the piece, the same as on the Key page. On a layer's pages: the voice. On the Chords page: the character of the chord walk |
| SELECT | Menu of the 12 Leads, on HOME and on every page with no function of its own (levels are under GLO). LFO page: the layer. Pattern page: the 8 named patterns. On the drum kit: the kit |
| MASTER | Volume |
| K1 K2 K3 K4 | The four values of the page (names on screen) |

On every page, the line above the knobs says briefly what the page is for (while you turn a knob, it explains the knob).

## The keys, one by one

**HOME** — main page: K1 Filter, K2 Evolve, K3 Tempo, K4 Drift. Filter (K1) shows for 3 seconds the curve that closes
(Shut) or opens (Open) the sound. Hold OCT+ for 2 s: automatic generation on/off.

**FX** — Space: Echo, Echo time, Feedback, Redux (Blur, Tone, Width and Size stay at the piece's values). Redux, on the
master like Ableton's: turning right lowers rate (44 kHz down to about 2 kHz) and bits (16 down to 4) together; 0 = off;
it is not saved. Press again: **Atmos**: K1 Rain, K2 Wind, K3 Space (reverb on the whole track, as if in space), K4 Tape
(wears out the whole track: lo-fi, saturation, dropouts): volume, 0-100; one noise plays at a time. Rain and wind show on
the road (trees and clouds).

**ENV** — Drone: Pedal, Reso, Phaser, Attack. Again: the Drone's sound (Colour, Release, Reverb, Echo).

**ARP** — Sequence: Density, Octave, Length, Grid. Again: sound (Cutoff, Decay, Reverb, Echo); Repeats (Repeat A, A time,
Repeat B, B time).

**LFO** — First page, **LFO**: SELECT chooses the layer (Drone, Seq, Lead, Seq 2, Atmos). K1 Shape (Sine, Triangle,
Ramp up, Ramp down, Square, Random), K2 Rate (one cycle in musical time: 4 bars, 2 bars, 1 bar, 2/4, 3/8, 1/4, 1/8,
1/12, 1/16, 1/32, chosen from a menu as on the drums; faster to the right; restarts from the first downbeat), K3 Depth
(0 = off), K4 Polarity (Bipolar, Up, Down). It moves the brightness of the layer, on top of its Move. It is not saved.
At the top, the wave scrolls under a fixed cursor. Press again: **Move** (SELECT the layer; Width, Time, Rate, Intro),
then the Lead (Phrases, Octave, Glide, Vibrato), then its sound, then the LFO again.

**EDIT** — Chords page (eight slots): K1 slot, the keys set the root, K2 type, K3 voicing, K4 Endless or Loop.
ALGORITHM changes the chord walk.

**SEQ** — Sequence 2: Zahlen, Octave, Length, Level. Again: sound; **Pattern** (K1 the lane, K2 Accent, K3 Zahlen, K4
Auto or Pattern; SELECT the 8 named patterns: Motorway, Nummern, Klang, Robotnik, Cosmolab, Europa, Radio, Metropolitan;
the white keys are the steps). **Zahlen (K3) applies to Seq and Seq 2 together.**

**SAVE** — Atmosphere (Density, Width, Drift, Air). Again: sound.

**GLO** — **Lines**: four knobs, K1 Drone, K2 Seq, K3 Seq 2, K4 Lead: volume, 0-100. A stopped layer shows 0; raise it and
it comes in on the bar. Again: Setup (Tune, MIDI out, Lights, Save). Again: Key (Memory, Root, Mode, Transpose). Hold GLO:
save (it also saves by itself after a few seconds).

**PLAY** — start and stop.

**REC** — One tap: **records the Sequence**. Then play the notes: each note is one step (16 at most; a tap on REC ends
earlier). Up to 8 notes: an 8-step sequence; more: 16. The key blinks while recording. **Double tap**: Dub Hold (the echo
repeats what it holds, the chord stays). **Held**: the grid of 16 effects on the white keys from F3 up.

**ARP** — the first page is the Lead's arpeggiator: Mode (Off, Up, Down, Up-Down, Random), Rate (1/4-1/32), Octaves (1-3),
Gate. With Mode on, held keys play in turn. It is not saved with the piece. ARP again: the Seq pages.

**SEL** — PERFORM: the keys play the Lead; the knobs are Ph.Drone (the Drone's phaser), Wet, Rise, Sweep. With SEL held:
white keys 7-11 are the moves, white key 6 the mix, the highest key makes the Lead forget. Hold SEL: Lock.

**OCT- / OCT+** — On the Sequence, Lead and Seq 2 pages: the octave, one step per press. Elsewhere, the drum machine: OCT+
switches it on/off, OCT- goes to the next pattern (13, from least to most aggressive: Boom Bap, House, Cassa, New Wave,
Dekadenz, Dritto, Motorik, Dembow, Amen, Electro, Italo, Love, Dubbin'). SELECT changes the kit (Wirfahrn, 707, 808, 909,
Linn, 303, Eleganz). K1 Kick, K2 Snare, K3 Hi-hat, K4 Bass: turning opens the line's **menu** (None, then its sounds; for
the bass: its lines), the knob scrolls the list, stay still for 1.5 s to select and the line starts on the next 1 or 3
(None: at once). Holding both for 5 s: update mode. **Quantized** (when stopped, everything is immediate): pattern, kit,
sounds, bass line, removed mutes and switching the drums on all start on the next first or third beat; the waiting name
blinks and "Drums starting" appears at the top.

## Quantized (while playing; when stopped everything is immediate)

- **Next 1 or 3 of the bar**: the voices (Drone, Sequence, Lead, Seq 2), drum changes, LFO shape, rate and polarity, and
  its Depth when coming from off.
- **Start of bar**: levels brought back in (Lines and PERFORM, with "Drone starting" etc. blinking in white), Length, Grid
  and Octave of Sequence and Seq 2, Root, Mode and Transpose, the eight chord slots, the notes of the scale (progressions on
  HOME), the Lead forgetting, the named patterns and automatic generation.
- **Next eighth**: the effects grid (REC held) and Dub Hold (REC double tap), one change per beat, in order.
- Immediate: setting mutes, continuous knobs (Filter, Wet, Energy, Duck, levels).
- **Changing piece**: the old piece fades out (synths first, then drums and bass) up to the start of a bar, at least half a
  bar later; there the new one comes in and rises in the same order. On HOME, beyond the trees, the Rheingold passes in the
  opposite direction (8 s). Under every "starting" a bar fills up until the moment; at the top, four ticks mark the beat.

## Removed in this version

GLO held 1.5 s (restoring the recipe), the Arc page (Lead in, Bridge, Arc and Memory stay at the piece's values), EDIT held
(next chord), HOME pressed twice (the Key page is now under GLO).

## For developers

Quick test: `host/build_host.sh` and `build/host/amb_host` (command script). The package is `wirfahrn.fwsc`. The large
buffer lives in the pool (`EN_POOL`): a RAM overflow only shows up in the GitHub build.

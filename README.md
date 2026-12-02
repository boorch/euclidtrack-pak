# EUCLIDTRACK for TrimUI Brick

EUCLIDTRACK is an experimental synth workstation for generating melodies and rhythms through euclidean sequencing and modulation. Four tracks, each with its own synth voice, euclidean sequencer, and effect chain, all driven from the Brick's buttons, drawing from a deep collection of engines spanning virtual analog, FM, physical models, sample romplers, wavetables and drum machines. Sixty four scenes, four modulators per track, twelve performance macros, generous saturation with many drive algorithms, a hybrid morphing delay/reverb with a resonator and a shimmer stage, a master bus live looper, and a mixer that lets you build a feedback network for unique organismic (and slightly dangerous) results!

![EUCLIDTRACK boot splash](https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/screenshots/01.png)

### First thing to know: press MENU for the menu, then open HELP

**EUCLIDTRACK has a full manual built in.** Press **MENU** (or **Select+Start**) at any time to open the main menu, then choose **HELP**: page-by-page reference on every control, view, and gesture. Whenever you are unsure how something works, that is the fastest place to look.

## A short history

EUCLIDTRACK started life as DRONAGE-S4, a project sideloaded onto the Torso S-4 to run alongside its vanilla OS. That version never went public: running it required some distinctly user-unfriendly steps, like replacing the CM4 inside the S-4 with one that has more RAM, and hacking the audio configuration of the S-4 OS. So the project gained a new life on the TrimUI Brick, a platform anyone can actually own, as the instrument you are holding now.

---

## Installing

**On NextUI:**

- Install or update EUCLIDTRACK through the **PakStore**. That is the easiest route and updates are one press.

**On other firmware:**

1. Download the latest `EUCLIDTRACK.pak.zip` from the [releases page](https://github.com/boorch/euclidtrack-pak/releases).
2. Unzip it and copy the `EUCLIDTRACK.pak` folder to your SD card under `Tools/tg5040/`.
3. Reinsert the card and launch **EUCLIDTRACK** from the Tools menu.

Your projects live in `/mnt/SDCARD/EUCLIDTRACK/`, outside the app folder. They survive updates and reinstalls. Back up that folder to back up your music.

## Launching and quitting

- Launch **EUCLIDTRACK** from the Tools menu.
- The device volume buttons work as usual. Master volume inside the app is a separate control (Utility Right plus dpad up/down) and always starts at unity on launch.
- To quit: press MENU, choose QUIT.

## Making sound: two switches stand between you and audio

A fresh boot is silent on purpose. Three things have to happen:

1. Most important thing: **Hold SELECT to bring up minimap**, use dpad to focus on a cell, release SELECT to jump on that view.
2. **Start the transport.** Tap and release START (a quick tap, not a hold). The tempo light starts flashing. Tap again to stop.
3. **Open at least one track's gate.** Hold START (or Utility Right) and press a face button: West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> is track 1, North <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E38.svg" height="16" alt="north"> is track 2, East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> is track 3, South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> is track 4. While you hold, the bottom row shows each track's gate state: ▶ means open, ■ means closed. A track with a closed gate makes no sound, no matter what else is set.
4. **Give the sequencer something to play.** On the EUCLID view, either raise **TRIGGERS** so the pattern has hits in it, or set **STEPS** all the way down to **Drone** for a continuous, infinite tone.

Transport running, a gate open, and a pattern with hits (or a drone): now you have sound.

---

## The screen

- **Top bar**: scene number, root note, scale, tempo. The small light next to the tempo flashes green on the downbeat and yellow on the other beats. While recording it turns into a dot and the downbeat flashes red instead.
- **Canvas**: the middle of the screen, showing a visualization of the active device (step grid, scope, mixer meters, and so on). It is a live picture of the current parameter state, not something you touch directly: all editing happens through the eight parameter cells below.
- **Param panel**: eight parameter cells in two rows of four, K1 to K4 on top, K5 to K8 below. The focused cell shows its label in bright white.
- **Corner icon**: the top right of the panel always shows where you are, prefixed by who owns the view. Track views read T1 to T4 before the icon, and a MODULATOR view that belongs to PERFORM or MIX shows that scope's icon in front instead, so two modulator views that look alike can always be told apart. An icon with a braille mark shows the page: ⠈ is page 1, ⠘ is page 2. In the MODULATOR view the icon takes the color of the active modulator.

| Icon | View |
|---|---|
| <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0536.svg" height="16" alt="EUCLID"> | EUCLID, the sequencer |
| <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF067D.svg" height="16" alt="ENGINE"> | ENGINE, the voice |
| <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0F9E.svg" height="16" alt="DIMENSION"> | DIMENSION, flanger and chorus |
| <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0232.svg" height="16" alt="FILTER"> | FILTER, eight band filterbank |
| <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF1853.svg" height="16" alt="COLOR"> | COLOR, drive and texture |
| <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0AC4.svg" height="16" alt="DRIFT"> | DRIFT, morphing delay/reverb |
| <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0EA2.svg" height="16" alt="MIX"> | MIX, the mixer |
| <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0803.svg" height="16" alt="PERFORM"> | PERFORM, macros |
| <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0FCF.svg" height="16" alt="SCENES"> | SCENES |
| <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF16DF.svg" height="16" alt="LOOPER"> | LOOPER, the master loop recorder |
| <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF095B.svg" height="16" alt="MODULATOR"> | MODULATOR (colored by slot) |

---

## Controls at a glance

**The face buttons are named by position:** B is South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> · Y is West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> · X is North <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E38.svg" height="16" alt="north"> · A is East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> 

| Button | Tap | Hold |
|---|---|---|
| Select | | **view map**, the navigation hub: jump anywhere, copy, paste, reset (see below) |
| dpad | move focus, navigate lists | key repeat |
| left stick (Brick Pro / Smart Pro) | mirrors the dpad, layer combos included | |
| right stick (Brick Pro / Smart Pro) | dials the focused param with no hold: left/right fine, up/down coarse | |
| South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> (B) | confirm in dialogs | EDIT: hold and use dpad to tweak the focused param (left/right fine, up/down coarse) |
| West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> (Y) | cell push, opens popups | |
| North <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E38.svg" height="16" alt="north"> (X) | TEMP scratchpad on/off | in PERFORM: macro picker |
| East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> (A) | cancel in dialogs, reset the focused param elsewhere, delete a character in text entry | in the LOAD browser: delete the project |
| L1 | | SHAPES layer: the four face buttons become the on screen action buttons; the deck row shows what each does |
| L2 | | CLEAR layer: faces become UNDO, REDO, RESET MOD, RESET PARAMS |
| L2 + R2 | randomize the current device | |
| R1 | MODULATOR view on/off | MOD assign · inside the MODULATOR view: + dpad left/right browses the four slots (release then stays in the view) |
| R2 | PERFORM view on/off | MACRO assign |
| Utility Right | | + faces: track gates 1 to 4 · + dpad up/down: master volume · + dpad left/right: tempo down/up 1 BPM |
| Utility Left | | + West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> tap: copy the current view · + West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> held about 1.5 s: copy the whole track · + North <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E38.svg" height="16" alt="north"> tap: paste into the current view |
| Start | play / stop | + faces: track gates 1 to 4 |
| MENU (or Select+Start) | project menu: SAVE, SAVE AS, LOAD, NEW, START RECORDING, OPTIONS, HELP, QUIT. Inside the menu, Select backs out one level | |
| L1+L2+R1+R2 | **sends panic**: every ring send snaps to zero instantly | |

Every layer announces itself on screen: hold L1, L2, Utility Left, Start or Utility Right and the bottom row lists what the face buttons do right now (shapes, the CLEAR stack, COPY and PASTE, or each track's gate state). Release the layer and the row returns to the device tab bar.

**Utility Left** and **Utility Right** are the two buttons under the screen. They are L3 and R3 on the original Brick, and L4 and R4 on the Brick Pro. On the Brick Pro the right stick also nudges the focused value, and clicking the right stick resets that value (with STICKS AS MACROS off; with it on, the right stick click is MACRO 10 instead).

---

## The core loop

1. Use the **dpad** to focus one of the eight parameter cells.
2. **Hold South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> and press the dpad** to change the value. Left and right are fine steps, up and down are coarse. On a Brick Pro or Smart Pro, the right stick does the same with no hold.
3. **West** <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> pushes into the focused cell. Cells with lists (engine type, waveform, scale) open a popup: dpad to choose, West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> or South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> to confirm, East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> to cancel.
4. **East** <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> resets the focused parameter to its default.

Pressing up from the top row of cells moves focus into the top bar: SCENE, ROOT, SCALE, TEMPO. The same South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> plus dpad gesture tweaks them. SCENE steps switch scenes instantly, with no quantize wait. East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> on ROOT, SCALE or TEMPO resets it (TEMPO goes back to 120). ROOT and SCALE are global (all four tracks) and stored per scene. Down returns to the parameter cells.

**Value peek**: while you hold South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> , the focused cell's label flips to its current value, so you can see it before you tweak. (With PREVIEW PARAM ON FIRST EDIT on, the first tweak of an untouched cell only reveals the value instead.)

---

## The view map (hold Select)

Hold **Select** to open the map. It is the navigation hub: every view, page, track and modulator is a cell.

```
T1   󰔶  󰙽⠈ 󰙽⠘  󰾞  󰈲  󱡓  󰫄⠈ 󰫄⠘ · 󰥛⠈ 󰥛⠘ 󰥛⠙ 󰥛⠛
T2   ...
T3   ...
T4   ...
MIX  󰺢⠈ 󰺢⠘ 󰺢⠙                     󰥛⠈ 󰥛⠘ 󰥛⠙ 󰥛⠛
PRF  󰠃                            󰥛⠈ 󰥛⠘ 󰥛⠙ 󰥛⠛
SCN  󰿏  󱛟
```

![The view map](https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/screenshots/05.png)

- Dpad steers. Up and down change row, left and right walk along a row, from a device through its pages to the modulators. A modulator column maps straight down between rows; the cursor stops at every edge and never wraps.
- **Release Select** to open the highlighted cell. Releasing without moving does nothing, so peeking is always safe.
- **Double-tap Select** quickly to latch the map open hands-free: steer without holding, then a single Select on a cell jumps there and unlatches, or MENU backs out with no jump. The chords below all work while it is latched.
- The white cell is where you came from. Modulator cells are colored: red, blue, green, yellow for modulators 1 to 4. The active modulator shows as a gray backed cell on the cursor's row.
- While the map is open:
  - **South** <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> sets the highlighted modulator as the active one without closing the map.
  - **West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> tap** copies the highlighted cell's settings. **West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> held about 1.5 s** copies the whole track of that row.
  - **North** <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E38.svg" height="16" alt="north"> pastes into the highlighted cell.
  - **East** <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> resets the highlighted cell's device, parameters and modulation both.

Copy and paste are smart: a device pastes onto the same device on another track, a modulator pastes onto any modulator cell (across tracks, MIX and PERFORM too), a whole track pastes onto a whole track.

---

## Tracks and gates

- **Start** toggles the transport.
- **Start (or Utility Right) held plus a face button** toggles a track's gate: West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> is track 1, North <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E38.svg" height="16" alt="north"> is track 2, East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> is track 3, South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> is track 4.
- A gated off track fades by its FADEOUT time and its reverb tail rings out naturally.
- Track selection follows the view map rows: open any cell on T3's row and track 3 becomes the selected track.

---

## The devices

### <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0536.svg" height="16" alt="EUCLID"> EUCLID, the sequencer

![The EUCLID view with its step grid](https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/screenshots/04.png)

| Cell | Does |
|---|---|
| STEPS | pattern length. The first choice below 2 is **Drone**: the gate holds open for a continuous tone and the pattern controls go inert |
| TRIGGERS | how many hits, spread evenly (the euclidean part) |
| RATE | clock division of this track |
| PROBABILITY | chance that each hit actually plays |
| SHIFT | rotates the pattern |
| PAD | appends silent steps after the pattern: the loop becomes STEPS plus PAD long, with the padding always resting. Great for odd loop lengths and breathing room |
| RESET BEAT | restarts the pattern every N beats |
| SHUFFLE | swing |

Two of these cells hide a popup on the cell push (West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> ; dpad chooses, West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> or South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> commits, East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> cancels):

- **TRIGGERS** picks the trigger mode, which sets how long each hit sustains. **TRIGGER** plucks: the note strikes and decays away at once, percussive. **GATE** holds the note at full level for the whole step and only lets LPG DECAY take it down once the step is over, so a slower RATE rings longer; back-to-back hits re-strike from silence, each carrying its own pitch. **TIE** holds across the whole run of back-to-back hits: one strike, full level to the next rest, pitch unchanged the whole way, decay at the end of the run. Engines that shape their own envelopes (the drums, Modal, String, the 6op FM banks, Hyper Chords, Speech, the River family, Greed, Cupid and Sophie EX) sound the same in TRIGGER and GATE. TIE is different on them: a held gate is a single rising edge, so a run of back-to-back hits strikes once and the rest of the run stays silent.
- **RATE** picks the timing feel. **STRAIGHT** is the plain division; **TRIPLET** squeezes three steps into the time of two (shorter, faster steps) and **DOTTED** stretches each step to one and a half times its straight length.

### <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF067D.svg" height="16" alt="ENGINE"> ENGINE, the voice

Page 1:

| Cell | Does |
|---|---|
| ENGINE | the synthesis model. Each model repurposes the three cells below in its own way (see [The engine models](#the-engine-models)) |
| HARMONICS | the model's first macro control |
| TIMBRE | the model's second macro control |
| MORPH | the model's third macro control |
| CUTOFF | the voice filter's frequency |
| RESONANCE | the voice filter's resonance. It also brings in drive as it rises, and the lowpass self-oscillates at the top |
| FILTER TYPE | morphs the filter continuously: a Moog-style ladder lowpass at 0, blending into a PoliVoks-style filter for bandpass in the middle and highpass at full. Prefer the pre-ladder voicing? Set LPF FLAVOR to POLIVOKS for that track under OPTIONS, then PROJECT SETTINGS, and the PoliVoks runs across the whole range, lowpass included |
| PITCH | the note, quantized to the global root and scale |

Page 2:

| Cell | Does |
|---|---|
| FADEIN | how long the track takes to fade in when its gate opens |
| FADEOUT | how long it takes to fade out when the gate closes. The DRIFT tail rings out past the fade |
| LPG DECAY | the plucked envelope's decay per hit. Plucks every engine in euclidean mode, drums and 6op FM included, so a short decay always shortens the sound |
| LPG COLOR | turn it up to add low-pass filtering with rising resonance, for squelchy acid filter sweeps at the top of its range. Acts on the synth engines; the self-enveloped ones (drums, modal, string, 6op, Hyper) shape their own tone, so it is greyed out there. Greed (33), Cupid (34) and Sophie EX (35) are the exceptions: they apply the knob per drum hit, so it stays live (on Sophie EX it adds FM grit rather than filtering, see its section) |
| VELOCITY | in euclidean mode: how hard each hit strikes, sampled once per trigger, so a modulator here makes accent patterns. In Drone mode: a continuous level control, so a modulator here makes smooth swells |
| OUT | which of the model's two outputs feed the chain: their mix, either one alone, or a true stereo split (straight or swapped) |

### <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0F9E.svg" height="16" alt="DIMENSION"> DIMENSION

A flanger and a chorus in series. Each has its own WET, so you can run either alone or both.

FL MODE and CH MODE are bipolar flavor cells. The center is the subtlest setting, each side leans into a named character, and everything between is a smooth blend, so a modulator can sweep the flavor without a jump.

| Cell | Does |
|---|---|
| FL MODE | flanger flavor. Negative is a hollow notching comb, positive a resonant jet, center a gentle modulated delay |
| FL RATE | flanger sweep speed |
| FL DEPTH | flanger sweep depth |
| FL WET | flanger dry/wet |
| CH MODE | chorus flavor. Negative is a warm Juno thickening, positive a wide, spacious spread, center between the two |
| CH RATE | chorus movement speed |
| CH DEPTH | chorus movement depth |
| CH WET | chorus dry/wet |

### <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0232.svg" height="16" alt="FILTER"> FILTER

Eight fixed bands, one cell per band, cut and boost around the middle. All eight are modulation targets, so a modulator can sweep the whole bank.

| Cell | Band |
|---|---|
| A | 90 Hz |
| B | 122 Hz |
| C | 225 Hz |
| D | 418 Hz |
| E | 777 Hz |
| F | 1.4 kHz |
| G | 2.7 kHz |
| H | 4 kHz |

### <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF1853.svg" height="16" alt="COLOR"> COLOR

| Cell | Does |
|---|---|
| ALGO | picks the saturation algorithm from a generous menu of drive flavors |
| DRIVE | how hard the signal pushes into the algorithm |
| BIAS | asymmetry: skews the drive for even-harmonic, pushed-transformer character |
| COMP | the per track compressor, sitting at the very end of the track's chain |
| BASE | low corner of the drive's tone filter |
| WIDTH | how many octaves above BASE stay open |
| DIRT | bipolar, silent at center. By default negative fades in tape hiss, positive vinyl crackle. Each track can swap the flavor to WHITE/PINK under OPTIONS, then PROJECT SETTINGS: generated noise (white on the negative side, pink on the positive) with amplitude-based excitation, so it opens with the track's level and fades out when the track goes quiet. Either flavor is added after the reverb, follows COLOR's BASE and WIDTH tone window, and stays a dry surface layer |
| WET | dry/wet of the drive section |

### <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0AC4.svg" height="16" alt="DRIFT"> DRIFT, the hybrid morphing delay/reverb

DRIFT is one machine that morphs between two identities: at low MORPH it is a clean stereo delay with ping pong cross feedback, at high MORPH a dense diffused reverb wash, and everywhere in between is playable space.

Page 1:

| Cell | Does |
|---|---|
| SIZE | room size, with a tape style pitch glide when moved |
| DAMP | high frequency decay of the tail |
| FEEDBACK | tail length. The top of the range goes over unity and self sustains into a saturating wall, on purpose |
| MORPH | crossfades clean stereo delay into diffused reverb wash. Low MORPH with high FEEDBACK is a ping pong echo |
| SHIFT | frequency shifter in the feedback path, in Hz, inharmonic by nature |
| MOTION | modulates the delay line lengths with a slow internal LFO, rate and depth rising together on one control: subtle settings breathe and shimmer the tail, high settings bend it into detuned, seasick movement |
| DUCK | the wet output ducks under the dry input and blooms back in the gaps |
| MIX | dry/wet. At zero nothing of DRIFT is heard, including the resonator and the shimmer |

Page 2:

| Cell | Does |
|---|---|
| WIDTH | stereo width of the wet, mono to very wide |
| SATURATION | brightness and drive of the wet top end |
| SHIMMER FBK | how much pitch shifted signal recirculates through the tail. Zero is off |
| SHIMMER AMT | the shimmer blend, bipolar. Center is off. Turning right fades in an octave up, then an octave down joins past halfway. Turning left fades in a fifth plus the octave together, then two octaves up join past halfway for the full choir |
| RESO TUNE | the resonator's pitch, quantized to root and scale |
| RESO DRIFT | spreads the resonator's upper voices away from pure harmony |
| RESO FBK | resonator ring length and brightness |
| RESO AMT | how much of the reverb input runs through the resonator. At full, the space breathes pure resonator |

The resonator is a three voice tuned comb bank sitting in front of the reverb. The shimmer is a granular pitch shifter inside the reverb's feedback loop, so every pass climbs through the chosen intervals.

---

## The engine models

Models 0 to 23 are the models of a well known open-source macro oscillator module; from 24 up they are custom engines built for this instrument. Every model reads the three cells below ENGINE (HARMONICS, TIMBRE, MORPH) in its own way, and produces two internal signals, OUT and AUX, that the OUT cell routes (mix, either one alone, or a true stereo split, see [ENGINE, the voice](#-engine-the-voice)).

The tables below say what each cell does per model. The custom engines get their own sections afterwards.

### Macro oscillator models 0 to 7

| # | Engine | What it is | HARMONICS | TIMBRE | MORPH | OUT | AUX |
|---|--------|-----------|-----------|--------|-------|-----|-----|
| 0 | VA + VCF | Virtual analog through a multimode filter | Filter character (24 dB to 12 dB) | Filter cutoff | WAVEFORM plus sub | Lowpass | Highpass (12 dB) |
| 1 | Phase Distort | Phase distortion synthesis | Distortion frequency | Distortion amount | Asymmetry | Synced carrier | Free-running carrier |
| 2 | 6op FM A | 6-operator FM, bank A (basses, synths) | Preset (32) | Modulator level | Envelope time-travel | FM voices | Same as OUT |
| 3 | 6op FM B | 6-operator FM, bank B (keys, plucks) | Preset (32) | Modulator level | Envelope time-travel | FM voices | Same as OUT |
| 4 | 6op FM C | 6-operator FM, bank C (organs, pads) | Preset (32) | Modulator level | Envelope time-travel | FM voices | Same as OUT |
| 5 | Wave Terrain | Wave terrain synthesis | Terrain select | Path radius | Path offset | Terrain height | Phase-distorted |
| 6 | StringMachine | String machine chorus and ensemble | Chord voicing ([tables](#chord-voicing-tables)) | Chorus and filter | WAVEFORM | Voices 1 and 3 | Voices 2 and 4 |
| 7 | Chiptune | Chiptune, 8-bit | Chord voicing ([tables](#chord-voicing-tables)) | Arpeggio type | Pulse width, sync | Square voices | NES triangle |

### Macro oscillator models 8 to 15

| # | Engine | What it is | HARMONICS | TIMBRE | MORPH | OUT | AUX |
|---|--------|-----------|-----------|--------|-------|-----|-----|
| 8 | Classic VA | Classic virtual analog | Detune: unison, 5th, octave, 12th, 15th | Variable square | Variable saw | Variable square | Hardsync sum |
| 9 | Waveshaper | Waveshaper with folder | Shaper waveform | Folder amount | Asymmetry | Waveshaper | Wavefolder |
| 10 | 2op Sine FM | 2-operator FM | Frequency ratio | Modulation index | Feedback | 2-op FM | Sub-oscillator |
| 11 | Grain Formant | Granular formant oscillator | Formant ratio | Formant frequency | Formant width | Granular formant | Windowed sines |
| 12 | Additive Osc | 24-partial additive | Spectral bumps | Prominent harmonic | Bump shape | All harmonics | Hammond subset |
| 13 | Wavetable | 4 banks of 8x8 wavetables | Bank | Row | Column | Hi-fi wavetable | Lo-fi 5-bit |
| 14 | Chord | Chord generator | Chord type ([tables](#chord-voicing-tables)) | Inversion, transpose | WAVEFORM | Chord voices | Root note |
| 15 | Speech | Speech synthesis (SAM, LPC, formant) | Synthesis type | Species (Dalek to chipmunk) | Phoneme, word | Speech | Unfiltered cords |

### Macro oscillator models 16 to 23

| # | Engine | What it is | HARMONICS | TIMBRE | MORPH | OUT | AUX |
|---|--------|-----------|-----------|--------|-------|-----|-----|
| 16 | Swarm | 8 detuned sawtooth voices | Pitch randomization | Grain density | Grain overlap | Sawtooth swarm | Sine swarm |
| 17 | Noise | Filtered noise | Filter type (LP, BP, HP) | Clock frequency | RESONANCE | Single filter | Dual band-pass |
| 18 | Particles | Particles and dust through resonators | Frequency randomization | Particle density | Filter type | Filtered particles | Raw dust |
| 19 | String | Inharmonic string (Karplus-Strong) | Inharmonicity | Excitation brightness | Decay, damping | String resonator | Raw exciter |
| 20 | Modal | Modal resonator (mallet, bow) | Material, inharmonicity | Excitation brightness | Decay | Modal resonator | Raw exciter |
| 21 | Bass Drum | Analog bass drum | Attack, overdrive | Brightness | Decay | Bridged T-network | FM triangle |
| 22 | Snare Drum | Analog snare drum | Harmonic and noise balance | Mode balance | Decay | T-networks plus noise | FM sines plus HP noise |
| 23 | Hi-Hat | Analog hi-hat | Metallic and noise balance | Highpass cutoff | Decay | Squares plus dirty VCA | Ring-mod plus clean VCA |

### Hyper Chords (24)

A 35-voice supersaw pad: five chord voices, each seven detuned oscillators, inspired by the Roland JP-8000. Unlike the original it morphs waveform, and it is true stereo, spreading its voices across the image.

| Cell | Does |
|---|---|
| HARMONICS | chord voicing, one of 11 shapes (see [Chord voicing tables](#chord-voicing-tables)) |
| TIMBRE | detune and stereo width: 0% mono unison, 50% JP-8000, 100% twice JP-8000 |
| MORPH | waveform: triangle at 0, saw at 50%, pulse at full |
| LPG DECAY | the AD envelope's decay, up to 20 seconds |

Start at 50% HARMONICS (unison) for a classic supersaw, drop toward 0% for sub-bass stacks, or climb past 60% for chords.

### VCous (25)

A 2D wavetable oscillator with noise FM. It morphs between two wavetables with gritty noise phase modulation.

| Cell | Does |
|---|---|
| HARMONICS | noise FM depth: clean at 0, dirty at full |
| TIMBRE | table A position (sweeps 256 waves) |
| MORPH | table B position (sweeps 256 waves) |

OUT is the sum of the two tables; AUX is their rectified difference, which reads like a waveshaper. Use a stereo OUT mode for wide wavetable textures.

### VCtar (26)

A 2D wavetable oscillator with ring modulation. HARMONICS drives ring mod on OUT and noise FM on AUX, so one control gives two timbral paths.

| Cell | Does |
|---|---|
| HARMONICS | ring-mod amount and carrier frequency (OUT), noise FM depth (AUX) |
| TIMBRE | table C position (sweeps 256 waves) |
| MORPH | table D position (sweeps 256 waves) |

The ring carrier climbs from clean (0%) through a 5x carrier (50%, metallic) to an 8x carrier (100%, screaming sidebands). OUT carries the ring-modulated tables; AUX carries noise-FM tables like VCous.

### Combust (27)

An atonal metallic resonator: parallel comb filters and wavefolding, tuned to harmonic and inharmonic ratios for bell-like and industrial textures.

| Cell | Does |
|---|---|
| HARMONICS | comb tuning: deep sub-bass at 0, bright upper partials at full |
| TIMBRE | comb brightness: dark at 0, cutting at full |
| MORPH | feedback: subtle at 0, ringing and self-oscillating at full |

OUT follows exact harmonic ratios (1x, 2x, 3x) and reinforces harmonics; AUX follows the in-between ratios (1.5x, 2.5x) for beating, dissonant metal.

### River (28)

A sample-based string quartet, and the only engine here whose notes overlap. Every new note starts its own chord with its own swell, so when the pitch changes the old chord fades out underneath the new one rising, like a section taking a new chord rather than one instrument being transposed.

| Cell | Does |
|---|---|
| HARMONICS | chord voicing, shared with Hyper (see [Chord voicing tables](#chord-voicing-tables)) |
| TIMBRE | bow-hand vibrato, depth and speed together, swelling in with the note. Each voice has its own speed, so the section never wobbles in lockstep |
| MORPH | swell time: fade in and fade out together, up to 6 seconds each |
| LPG DECAY | an extra release tail in euclidean mode, up to 20 seconds. No effect in Drone |

In Drone it sustains and glides: a sudden pitch change starts a new chord, slow modulation just slides, so a moving LFO will not machine-gun notes at you. In euclidean modes every trigger starts a chord. The lowest notes drag like slowed tape, worth leaning into or avoiding. Polyphony is 20 overlapping notes.

### Hamlin (29)

A Hammond-style organ built on River's sample player. The one difference from River is the vibrato: here it is shared across the whole section, coherent like a scanner rather than five separate players.

| Cell | Does |
|---|---|
| HARMONICS | chord voicing, the same 11 shapes as Hyper and River (see [Chord voicing tables](#chord-voicing-tables)) |
| TIMBRE | vibrato: one shared movement across the section, depth and speed together, swelling in with the note. 0% is dead straight |
| MORPH | swell time: fade in and fade out together, up to 6 seconds each |
| LPG DECAY | an extra release tail in euclidean mode. No effect in Drone |

Want tremolo? Modulate VOLUME with an LFO. OUT is the left channel, AUX the right, the section panned across the image. Polyphony is 20 overlapping notes.

### Stratos (30)

A guitar built on River's sample player, but one-shot: each note plays through its own natural decay and rings out rather than looping.

| Cell | Does |
|---|---|
| HARMONICS | chord voicing, the same 11 shapes as Hyper and River (see [Chord voicing tables](#chord-voicing-tables)) |
| TIMBRE | strum: the chord tones fan out in time by a random per-note delay, up to a slow half-second strum at full. The root never delays. 0% strikes the chord as one block |
| MORPH | attack and release, up to 6 seconds each, riding on top of each note's own decay |
| LPG DECAY | an extra release tail in euclidean mode. No effect in Drone |

The strum spreads only the accompanying chord tones, never the root, and never bunches them together at full TIMBRE. OUT is the left channel, AUX the right. Polyphony is 20 overlapping notes.

### Felt (31)

A soft-pressed piano, the same one-shot engine as Stratos with felt-piano samples.

| Cell | Does |
|---|---|
| HARMONICS | chord voicing, the same 11 shapes as Hyper and River (see [Chord voicing tables](#chord-voicing-tables)) |
| TIMBRE | strum: the chord tones fan out in time by a random per-note delay, up to a slow half-second strum at full. The root never delays. 0% strikes the chord as one block |
| MORPH | attack and release, up to 6 seconds each, riding on top of each note's own decay |
| LPG DECAY | an extra release tail in euclidean mode. No effect in Drone |

OUT is the left channel, AUX the right. Polyphony is 20 overlapping notes.

### WaveSurf (32)

Two 2D wavetable scanners sharing one set of controls, ported from grampus. OUT surfs a pair of tables picked from the first half of a 20-table pool; AUX surfs the matching pair from the second half. So OUT and AUX each solo a two-table scanner, MIX plays all four tables at once, and STEREO puts one scanner on each speaker.

| Cell | Does |
|---|---|
| HARMONICS | table-pair picker, 100 slots. The percent readout spells the pair: 37% plays tables 03 and 07 on OUT, and the same digits shifted into the second half (13 and 17) on AUX |
| TIMBRE | scan position in the first table of each pair (256 waves) |
| MORPH | scan position in the second table (256 waves). It also blends the pair: 0% is pure first table, 100% pure second |

Pair changes crossfade over 10 ms, so HARMONICS can be modulated to step through table pairs without clicks.

### Greed (33)

A sample drum machine with baked grooves, inspired by a well known preset-rhythm eurorack module. Four channels (BD, SD, CYM, PERC) play preset multitrack patterns from 8 sampled kits; each param reads as a digit pair (tens and ones) on a 100-slot picker, so the percent readout spells the settings.

| Cell | Does |
|---|---|
| HARMONICS | tens digit picks the BD pattern, ones digit the SD pattern, 1 to 9 per channel. Digit 0 switches that channel off |
| TIMBRE | tens digit picks the CYM pattern, ones digit the PERC pattern, same rule: 0 is off |
| MORPH | density: tens digit for BD+SD, ones for CYM+PERC. 0 plays only the anchor hits, 9 every authored ghost; louder hits survive lower densities |

On Greed these three cells step whole digits: a fine nudge moves exactly one ones digit (1 percent) and a coarse nudge jumps one tens digit (10 percent), instead of the usual 0.2 and 5 percent steps.

The track's euclidean sequencer never writes the rhythm. The groove rides the transport clock on the track's own step grid, so SEQ RATE sets the groove tempo and SHUFFLE swings it, and each euclid trigger only makes its own step audible: sparse patterns punch holes in a steady groove and rotation shifts which slices you hear. Tracks at the same rate stay phase aligned; different rates go polymetric. In the drone gate mode the held gate makes every step audible: the full groove plays with no trigs. Equal pattern digits are style-matched across channels (1 to 3 techno and house, 4 to 5 2step, 6 to 7 rock and funk, 8 breaks, 9 displaced); mixing digits across channels is the playground.

The octave of the note picks the kit (C0 to B0 is kit 1, up to C7 and above for kit 8), and within the octave each key is a fine tune step of a third of a semitone centered on F#: C tunes down 2 semitones, F# plays the samples as recorded, B tunes up 1.7. Pitch ignores the global scale quantize here (it is a tune knob, not a melody), and pitch modulation that crosses an octave flips kits mid-groove. OUT carries the BD channel alone, AUX carries SD, CYM and PERC, so MIX plays the full kit and STEREO puts the kick on the left with everything else on the right. Hits play at 12-bit 32 kHz with the usual drum machine chokes (kick main and ghost cut each other, same for snare, closed hat cuts open hat), and how long they ring is LPG DECAY's call: every hit gets its own linear decay, from clicky chokes up to 2 seconds at full, where samples run to their natural end. LPG COLOR closes a per-hit low pass filter that rides each hit's decay, so hits open bright and darken as they die. Both knobs stay live in the drone gate mode, unlike on the other engines.

### Cupid (34)

Greed's twin: the same drum machine voiced by its own bank of 8 sampled kits, a different sound library on identical controls. Everything written about Greed applies here unchanged: the digit-pair pattern pickers, the whole-digit steps, the groove riding the transport clock, the octave kit picker with its third-of-a-semitone fine tune, the BD-on-OUT split, the chokes, and the live LPG knobs in drone. Pick Greed or Cupid by ear.

### Sophie EX (35)

Greed's grooves played by synthesized FM drums instead of samples. The pattern brain is Greed's, unchanged: the same digit-pair HARMONICS, TIMBRE and MORPH (with the whole-digit steps), the same four channels and densities, the groove riding the transport clock on the track's step grid (SEQ RATE and SHUFFLE), euclid triggers choosing which steps you hear, the full groove in the drone gate mode, and the same chokes. What changes is the sound and what four of the cells mean.

| Cell | Does |
|---|---|
| PITCH | the octave picks one of 9 kits, as on Greed for the first eight (C0 to B0 is kit 1, up to C7 for kit 8), plus a ninth from C8 up. Within the octave each key nudges the whole kit by a third of a semitone centered on F#: C plays 2 semitones down, F# as designed, B 1.7 up. It ignores the global scale quantize |
| LPG DECAY | each hit's length relative to the kit's own design. The middle plays every drum as designed, so a kit keeps its shape (short hats, long crash); turning it down shortens every hit to as little as a quarter, turning it up stretches them to four times |
| LPG COLOR | 0 plays the kit as designed. Turning it up makes every drum richer, then more metallic and unstable, in a way that suits each drum: kicks get punchier and dirtier (never metallic), toms ring with a long electronic zap, noise drums (snares, rims, hats) brighten and then fizz and rattle, cymbals and claps shimmer longer and then break up. The first 60 percent is the richer half, the rest the unstable half |
| OUT | OUT carries the whole kit clean (no crush, drive or ring), AUX the whole kit with its grit. So MIX is parallel saturation, STEREO puts the clean kit on the left and the gritty kit on the right, and OUT or AUX alone picks how much grit you hear |

The nine kits:

| Kit | Character |
|---|---|
| 1 Factory | the engine's own factory drums: kick, ghost kick, snare, rim, closed and open hats, ride, three toms |
| 2 Electro | a deep zappy kick with a full, fast pitch drop, a resonant filter sweep and a short body, a tight snappy snare and a dry clap, a short bright hat, zappy electronic toms with big pitch sweeps, a cowbell-like bell |
| 3 Boom | clean sine bodies with a receding edge: a long round kick, booming toms and snare, a cowbell and bright ticking hats |
| 4 Pipe | hollow and industrial: a deep kick dropping fast from high with a hollow resonant filter sweep, snares with a ringing body, ringing ring-modulated pipe toms, a long bell |
| 5 Smooth | dub: a deep round kick with a long tail, a soft snare, ringing toms, long open hats and a washy ride, smooth feedback throughout |
| 6 Grit | industrial and hard techno: a hard folded kick with a high resonance filter sweep, metallic noisy snares, a clanging crash, harsh toms; clean bright hats. The crush and drive on top are part of the grit, so they sound on AUX |
| 7 Ring | minimal: a deep kick with a very fast full pitch drop, very short, dry, clicky drums and resonant plinky percussion. Short combs ring on AUX as metallic flavour; OUT plays the kit without them |
| 8 Shard | digital: stepped carriers, high registers and odd ratios, a zappy kick with a digital click, glitchy short hats |
| 9 Neuro | drum n bass and neuro: an extremely low, long kick with a loud transient, a punchy, short, high FM snare, short noisy hats, a very tonal metallic ride, metallic FM toms |

Every kit's hats sit high and noisy (never below A#4 at the lowest key), and every snare has a body in the snare register.

Every hit captures PITCH, LPG DECAY and LPG COLOR at the moment it strikes and keeps them while it rings, so modulating any of the three makes each hit different without retuning or reshaping the ones already sounding (a pitch modulation crossing an octave changes the kit from the next hit on). Both LPG knobs stay live in the drone gate mode, as on Greed.

Under almost every synthesized hit plays a short sampled transient (the two shortest hats go without) (a click, snap, tick or metal plate that suits the drum), clean and at the same level on OUT and AUX, and untouched by LPG COLOR and LPG DECAY. The kicks pass through a gentle saturation that keeps their peak and thickens their body, for punch. Each kit's kick has its own pitch drop, in depth and speed; some (Electro, Pipe, Grit) also sweep a resonant low-pass filter down with it. On kicks, LPG COLOR deepens each kick's own pitch drop and starts its filter sweep higher. The three cymbal channels have a shimmer, a small modulated room that LPG COLOR opens toward a long wash at full; some kits already have a little of it at 0 (Pipe's bell, Smooth's open hat and ride, Shard's ride).

---

## Chord voicing tables

Five engines build chords from the **HARMONICS** control, which selects one of 11 voicings at every 10%:

| # | Engine | HARMONICS |
|---|--------|-----------|
| **6** | StringMachine | chord |
| **7** | Chiptune | chord, arpeggiated when clocked |
| **14** | Chord | chord type |
| **24** | Hyper Chords | chord voicing |
| **28** | River | chord voicing |

**Which table they read depends on the SCALE**, which is global (all four tracks) and set in the top bar. New projects start on a scale, so the scale-aware table is what you get by default.

| Engines | Scale set | Scale off, or too dense |
|---------|-----------|-------------------------|
| 24 Hyper, 28 River | **Scale-aware** | **Hyper's chromatic table** |
| 6 StringMachine, 7 Chiptune, 14 Chord | **Scale-aware** | **Classic chord list** |

So there are three tables in total: one scale-aware table shared by all five engines, and two different chromatic fallbacks, because Hyper's own voicings and the classic chord list are not the same set.

"Too dense" means any of these:

| Condition | Result |
|-----------|--------|
| SCALE = OFF | Chromatic |
| SCALE = CHR (Chromatic) | Chromatic (12 notes exceeds the 9-degree limit) |
| A user Scala scale with more than 9 notes | Chromatic |

The 9-degree limit exists because past that, scale degrees stop being chord tones: in a 12-note chromatic scale, "degree 2" is a whole tone, so a 1-3-5 shape would come out as a cluster rather than a triad. That makes CHR read as "leave my chords alone".

### Scale-aware table (a scale set, the default)

Voicings are built from **scale degrees counted from the played note**, not from fixed semitone distances. So the chord stays in key, and **its quality follows the degree it lands on**: a triad on the 2nd degree of a major scale comes out minor, exactly as it would if you harmonised the scale by hand.

`(p,d)` below means: `p` periods (octaves) up, then `d` scale steps up from the played note. So `(0,0)` is the played note, `(1,2)` is two scale steps above it and an octave up. Every shape includes `(0,0)`, so the note you played is always sounding.

| Harm % | Shape | Degrees `(p,d)` | On C (C major) | On D (C major) |
|--------|-------|-----------------|----------------|----------------|
| **0%** | Deep Sub | (-1,0) (-1,0) (0,0) (0,0) (1,0) | -12, -12, 0, 0, +12 | -12, -12, 0, 0, +12 |
| **10%** | Sub + Unison | (-1,0) (0,0) (0,0) (0,0) (1,0) | -12, 0, 0, 0, +12 | -12, 0, 0, 0, +12 |
| **20%** | Octave High | (0,0) (1,0) (2,0) (2,0) (3,0) | 0, +12, +24, +24, +36 | 0, +12, +24, +24, +36 |
| **30%** | Open 5ths | (0,0) (1,0) (1,4) (2,0) (2,4) | 0, +12, +19, +24, +31 | 0, +12, +19, +24, +31 |
| **40%** | Unison + Oct | (0,0) (0,0) (1,0) (1,0) (2,0) | 0, 0, +12, +12, +24 | 0, 0, +12, +12, +24 |
| **50%** | **Unison** | (0,0) (0,0) (0,0) (0,0) (0,0) | 0, 0, 0, 0, 0 | 0, 0, 0, 0, 0 |
| **60%** | Triad, close | (0,0) (1,0) (1,2) (1,4) (2,2) | 0, +12, +16, +19, +28 | 0, +12, +15, +19, +27 |
| **70%** | Triad, open | (0,0) (1,2) (1,4) (2,0) (2,4) | 0, +16, +19, +24, +31 | 0, +15, +19, +24, +31 |
| **80%** | 7th | (0,0) (1,2) (1,4) (1,6) (2,0) | 0, +16, +19, +23, +24 | 0, +15, +19, +22, +24 |
| **90%** | 9th | (0,0) (1,2) (1,4) (1,6) (2,1) | 0, +16, +19, +23, +26 | 0, +15, +19, +22, +26 |
| **100%** | Quintal | (0,0) (0,4) (1,0) (1,4) (2,1) | 0, +7, +12, +19, +26 | 0, +7, +12, +19, +26 |

Notes on reading this table:

- **0-50% and 100% are identical in both tables.** They are built from octaves, unisons and fifths, which are the same interval in any scale this engine accepts.
- **60% covers both minor and major.** Because quality comes from the scale, one triad shape does the job of the chromatic table's separate Minor and Major. That freed a slot, which 70% now uses for a second triad voicing (fifth on top, no octave doubling) rather than a different chord.
- **No shape uses two neighbouring notes of the scale.** A suspended voicing does exactly that, and wherever the scale has a semitone step (E to F, and B to C, in a major scale) the two notes end up a semitone apart in the same octave, which reads as a wrong chord rather than a colour. That is why there is no sus voicing here. Triads, 7ths, 9ths and the quintal shape all skip notes, so they stay clear of it in every key.
- **80%'s semitone is deliberate.** Its 7th sits one semitone under the octave root, which is the major 7th's own colour, and it is the same in the chromatic table.
- **Smaller scales still work.** On a 5-note scale, degrees past the end wrap into the next octave, so a triad on a pentatonic comes out as `0, +12, +16, +21, +28` rather than collapsing.

#### Engines 6, 7 and 14 use a four-note reduction

Hyper and River voice five notes, while the classic chord generator holds four and expands them to five voices itself when it applies inversions. So those three engines read a four-note version of the same shapes, in the same slots and the same order:

| Harm % | Shape | On C (C major) | On D (C major) |
|--------|-------|----------------|----------------|
| **0%** | Deep Sub | -12, -12, 0, +12 | -12, -12, 0, +12 |
| **10%** | Sub + Unison | -12, 0, 0, +12 | -12, 0, 0, +12 |
| **20%** | Octave High | 0, +12, +24, +36 | 0, +12, +24, +36 |
| **30%** | Open 5ths | 0, +12, +19, +31 | 0, +12, +19, +31 |
| **40%** | Unison + Oct | 0, 0, +12, +24 | 0, 0, +12, +24 |
| **50%** | **Unison** | 0, 0, 0, 0 | 0, 0, 0, 0 |
| **60%** | Triad, close | 0, +12, +16, +19 | 0, +12, +15, +19 |
| **70%** | Triad, open | 0, +16, +19, +31 | 0, +15, +19, +31 |
| **80%** | 7th | 0, +16, +19, +23 | 0, +15, +19, +22 |
| **90%** | 9th | 0, +19, +23, +26 | 0, +19, +22, +26 |
| **100%** | Quintal | 0, +7, +19, +26 | 0, +7, +19, +26 |

Most shapes just drop the top voice, which is usually a doubling. **90% is the exception**: its ninth is the top voice, so dropping that would make it identical to the 7th. It drops the third instead, which is why 90% has no third while 80% does.

On Chiptune the arpeggiator steps through the distinct notes of the voicing after folding them into one octave, so the octave and unison shapes (0-50%) arpeggiate a single note rather than repeating the same pitch four times.

### Hyper's chromatic table (Hyper and River, no scale)

Fixed semitone offsets, ignoring any scale. Values between presets are linearly interpolated, so HARMONICS sweeps continuously here.

| Harm % | Chord | Intervals (semitones) | Character |
|--------|-------|-----------------------|-----------|
| **0%** | Deep Sub | -12, -12, 0, 0, +12 | Massive sub-bass with octave above |
| **10%** | Sub + Unison | -12, 0, 0, 0, +12 | Sub-bass with unison center |
| **20%** | Octave High | 0, +12, +24, +24, +36 | Bright, high stacked octaves |
| **30%** | Power 5ths | 0, +12, +19, +24, +31 | Classic power chord voicing |
| **40%** | Unison + Oct | 0, 0, +12, +12, +24 | Unison with octave doubling |
| **50%** | **Unison** | 0, 0, 0, 0, 0 | **Default**, pure supersaw unison |
| **60%** | Minor | 0, +12, +15, +19, +27 | Minor chord with extensions |
| **70%** | Major | 0, +12, +16, +19, +28 | Major chord with extensions |
| **80%** | Minor 7th | 0, +15, +19, +22, +24 | Dark minor 7th voicing |
| **90%** | Major 7th | 0, +16, +19, +23, +24 | Bright major 7th voicing |
| **100%** | Rich 5ths | 0, +7, +12, +19, +26 | Neutral, shimmery stacked 5ths |

In the scale-aware table the preset is snapped to the nearest 10% instead of interpolated, because interpolating between two sets of scale degrees would produce pitches that are not in the scale.

### Classic chord list (engines 6, 7 and 14, no scale)

The classic chord generator's list, a palette of chord types rather than a thin-to-thick density ramp.

| Harm % | Chord | Intervals (semitones) |
|--------|-------|-----------------------|
| **0%** | OCT | 0, 0, +12, +12 |
| **10%** | 5 | 0, +7, +7, +12 |
| **20%** | sus4 | 0, +5, +7, +12 |
| **30%** | m | 0, +3, +7, +12 |
| **40%** | m7 | 0, +3, +7, +10 |
| **50%** | m9 | 0, +3, +10, +14 |
| **60%** | m11 | 0, +3, +10, +17 |
| **70%** | 69 | 0, +2, +9, +16 |
| **80%** | M9 | 0, +4, +11, +14 |
| **90%** | M7 | 0, +4, +7, +11 |
| **100%** | M | 0, +4, +7, +12 |

Two differences worth knowing if you switch a project between this and the scale-aware table:

- **The knob means something different.** This list runs octave, fifth, then minor chords, then major ones. The scale-aware list runs thin to thick, with unison at the middle. So the same HARMONICS setting gives a very different chord.
- **Major and minor are separate slots here.** They cannot be in the scale-aware table, because quality comes from the scale degree: one triad shape covers both. That is what frees the slots the scale-aware table spends on a second triad voicing and the 9th.

On Chord the intervals shown are before inversion. **TIMBRE applies inversions and transpositions** on Chiptune and Chord, which rotates the voicing and shifts voices by octaves, so what you hear also depends on that control.

### Changing root or scale while playing

Both are read every block, so moving ROOT or SCALE re-voices held chords on the next block. Nothing needs re-triggering on Hyper, StringMachine, Chord or Chiptune.

**River is the exception.** It captures each note's chord when the note articulates, so notes that are already sounding keep the voicing they were born with. A scale or root change is heard on the next note you trigger, not on the tail that is still ringing. That is deliberate: it is what stops a decaying chord being retuned underneath a new one.

---

## <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0EA2.svg" height="16" alt="MIX"> MIX

Page 1: VOLUME and TONE per track. Page 2: PAN per track, then the master strip:

| Cell | Does |
|---|---|
| MASTER COMP | bipolar: negative pumps (sidechain duck), zero bypasses, positive glues. The row under it is a live gain reduction meter |
| SC SOURCE | what the compressor listens to: the master sum, or one track (point it at your kick for classic pumping) |
| SC FILTER | tone tilt on the listening signal only |
| BASS MONO | collapses the low band to mono, crossover 30 to 200 Hz |

In MIX view, the shape layer (hold L1) mutes and unmutes tracks. Mute is a hard cut after everything; gates fade and leave tails.

### The feedback network (MIX page 3)

Page 3 turns the four tracks into a network. Eight **ring sends**, both directions around the circle:

```
K1..K4  forward:  SEND T1>T2   T2>T3   T3>T4   T4>T1
K5..K8  reverse:  SEND T2>T1   T3>T2   T4>T3   T1>T4
```

The rows are aligned so every COLUMN is a mutual pair: the cell under
T1>T2 is T2>T1, and so on. Raise both cells in one column and you have
an instant two track feedback loop.

The network, drawn out:

```
    ┌───────────────────◄── T4>T1 ──◄───────────────────┐
    │                                                   │
  ┌─▼──┐   T1>T2   ┌────┐   T2>T3   ┌────┐   T3>T4   ┌──┴─┐
  │    │ ────────► │    │ ────────► │    │ ────────► │    │
  │ T1 │           │ T2 │           │ T3 │           │ T4 │
  │    │ ◄──────── │    │ ◄──────── │    │ ◄──────── │    │
  └─┬──┘   T2>T1   └────┘   T3>T2   └────┘   T4>T3   └──▲─┘
    │                                                   │
    └───────────────────►── T1>T4 ──►───────────────────┘
```

And where a send lands inside the receiving track:

```
  neighbor sends ─────┐
                      ▼
  OSC ───────────────(+)─► DIMENSION ► FILTER ► COLOR ► DRIFT ─┐
                                                               │
       out ◄── fader ◄──┬──────────────────────────────────────┘
                        │
                        └─► tap feeding this track's own sends
```

Each send feeds that track's finished sound (taken before its fader) into the start of the named track's chain, so the sent signal rides the whole destination chain: filter, color, drive, reverb, everything. Because both rings close the circle, sends can feed back into themselves through the other tracks. A high-pass and a soft-clip guard every injection, so the network saturates musically instead of running away.

Things to know:

- The tap is **pre-fader**: pulling a track's volume mutes its direct sound but keeps it feeding the network. That is a feature: a track can become a silent processor for its neighbors.
- A **gated-off track silences whatever is sent through it**. The send rides the target's gate, so playing gates live also plays the network.
- All eight sends are **modulation targets**.
- Escape hatches: East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> on a focused send resets it, and **gripping all four shoulders at once (L1+L2+R1+R2) snaps every send to zero from anywhere**. That grip is the big red button: when the network gets away from you, grab everything. (The CLEAR layer's RESET PARAMS resets the mixer's levels, pan and tone, not the sends.)

**Recipes to start with:**

- **Delay into reverb.** Set T1's DRIFT to low MORPH with high FEEDBACK (its delay mode) and T2's to high MORPH with FEEDBACK around 70 and a generous SIZE, then raise SEND T1>T2. T1's hits echo in its own delay, and every echo drifts onward into T2's reverb: the classic delay feeding a reverb, split across two tracks with separate tone controls over each stage.
- **Ethereal delay lines.** Both tracks on low MORPH, high FEEDBACK, slightly different SIZE values, sends raised both ways between them. The two delays feed each other and the echoes stagger into long irregular trails that never quite repeat. Add a touch of Shimmer on one side and the trails start climbing.
- **The silent processor.** Turn T4's TRIGGERS to zero so it plays nothing of its own, then dial its filter, COLOR and DRIFT as an effect chain and send T3 into it. You just built a return channel.
- **The breathing mix.** Map a slow LFO onto one send with a small amount. The cross-bleed swells and fades and the whole mix starts to move on its own.
- **The ecosystem.** Raise several sends to around 30 or 40 percent with DRIFT wet and FEEDBACK high on every track, then perform with the track gates: every gate you open or close reroutes the whole network. This is the deep end.

**A warning about extreme feedback.** With several sends high and DRIFT FEEDBACK past its self-sustain point, the network becomes a self oscillating instrument. The output is always limited and cannot clip or run away, but it can jump from quiet to VERY loud in an instant, and screaming resonances are part of the deal. Turn the master volume down before you go exploring, be gentle with headphones, and remember the fast exits: grab all four shoulders at once (every send snaps to zero), or stop the transport. What happens in the network is your responsibility. Have fun.

The master bus ends in a lookahead limiter. It is always on, not a control you set; four loud tracks cannot clip the output.

---

## <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF16DF.svg" height="16" alt="LOOPER"> LOOPER

A single loop that records the **whole master bus**, always locked to the clock. Capture the live mix, crossfade over to the loop, load a different project, and fade back in, all in time. It is built for live sets and for DJ-style transitions between projects.

![The LOOPER view](https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/screenshots/06.png)

Open it from the view map: it sits on the last row, next to <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0FCF.svg" height="16" alt="SCENES"> SCENES.

### Recording

With the shape layer (hold L1), **West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> is the record shape** and **North <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E38.svg" height="16" alt="north"> is OVERDUB ∞**. What West does reads the loop's current state:

| State | West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> does |
|---|---|
| empty | arms a capture. It punches in on the next QUANTIZE boundary and records up to LOOP LEN beats |
| recording | **PUNCH OUT**: finishes the loop now, at the full LOOP LEN. Whatever you did not record is silence |
| playing | **OVERDUB 1**: layers one pass onto the loop, punching in on the next boundary |
| overdubbing | **PUNCH OUT**: ends the pass, for OVERDUB 1 or OVERDUB ∞ |
| armed | cancels the arm |

North <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E38.svg" height="16" alt="north"> **OVERDUB ∞** arms an endless overdub from a playing loop: it keeps layering until you punch out with West. While it runs it drops off the deck and West reads PUNCH OUT; pressing North during an OVERDUB 1 turns that pass endless.

**LOOP LEN is the loop's duration.** A punch-out never shortens the loop: it stays LOOP LEN beats, and any time you did not record is silence, or the layer beneath for an overdub. Set the length before you record.

**Stopping restarts a capture.** Stop the transport while you are recording and the take in progress is discarded. The next play re-arms and records fresh from the top. A finished loop is not affected: it just restarts in time and keeps sounding through a stop.

Once captured, the loop always plays. It restarts from the top every time the transport starts, and it keeps sounding through a stop, so you can fade a loop out by hand while everything else is silent.

### The cells

| Cell | Does |
|---|---|
| XFADE | equal-power crossfade from the live mix into the loop. Never saved |
| LOOP LEN | loop length in beats: 4, 8, 16, 32, 64 or 128 |
| QUANTIZE | the punch in and out grid: 1, 2, 4, 8 or 16 beats |
| OVERDUB FBK | overdub feedback: 0 replaces the old layer, 100 percent stacks layers forever. With OVERDUB ∞ this is how the layers build |
| TONE | the same bipolar DJ filter as the mixer's TONE, on the loop only. Negative is low-pass, positive is high-pass, center is flat. Never saved |

The canvas draws the loop as a waveform: red while recording, dim white while playing, with a bright playhead riding across it.

### Clearing

The CLEAR layer (hold L2) here becomes UNDO, REDO, ERASE BUFFER and RESET PARAMS. RESET PARAMS (South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> ) returns XFADE, LOOP LEN, QUANTIZE and OVERDUB FBK to their defaults but leaves TONE and the audio alone. ERASE BUFFER (East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> ) drops the captured loop, so it asks first: West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> confirms, South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> cancels. Both answer the prompt even while you keep L2 held.

### What saves

The looper saves nothing to the project. LOOP LEN, QUANTIZE, OVERDUB FBK, XFADE, TONE and the recorded audio are all live session state: they survive loading another project and starting a new one, so a loop you are performing never changes under you when you switch projects. That is the whole point. To hold it fully in sync across a switch, also turn on **KEEP BPM ON LOAD** in OPTIONS (see below), which keeps the tempo through both load and new. The only thing that resets the looper is a fresh boot or an explicit ERASE / RESET PARAMS.

---

## <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0FCF.svg" height="16" alt="SCENES"> Scenes and TEMP

A scene is a full snapshot of everything. Sixty four slots.

- In SCENES view: dpad up/down moves the cursor, West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> launches or selects. With the shape layer (hold L1): West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> LAUNCH, North <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E38.svg" height="16" alt="north"> LOCK, East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> RANDOM (launch a random saved scene), South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> CHAIN (add the scene to the chain).
- Left/right move across the CHANCE, RULE and QUANTIZE cells, which control automatic scene advancing: chance to fire, what to launch, and the launch quantize grid. On the QUANTIZE cell, West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> opens the time-division popup.
- Launches wait for the quantize boundary; the top bar shows the queued jump. For instant switching use the SCENE slot in the top bar.
- **TEMP** (North <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E38.svg" height="16" alt="north"> tap) is a scratchpad: experiment freely, tap North <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E38.svg" height="16" alt="north"> again and everything reverts. Saving is blocked while TEMP is active.

**LOCK freezes a scene.** Normally, edits you make while a scene is active are written back into it when you switch away, so scenes remember what you did. A locked scene refuses that write back: tweak it as hard as you like during a performance, and relaunching it snaps back to exactly the state you locked. Unlock to make edits stick again.

---

## <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF095B.svg" height="16" alt="MODULATOR"> Modulation

Four modulators per track, four for MIX, four for PERFORM. Each is an LFO with waveform, rate, phase, skew, smoothing and more. The four slots have fixed colors everywhere in the app: **1 red, 2 blue, 3 green, 4 yellow**.

![A sample and hold modulator: route it to pitch and the rhythm becomes a melody](https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/screenshots/03.png)

- **Tap R1**: the MODULATOR view for the active slot, with a live scope. The main cell cycles waveforms. With the shape layer (hold L1), West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> opens the waveform category menu and South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> rerolls random shapes.
- Waveforms: Sine, Tri, Saw up, Saw down, Square, sample and hold (random and seeded), plus follower shapes that react to another track's audio or gates, and step sequence shapes.
- Follower shapes swap the cells to INPUT, ATTACK, RELEASE and FILTER IN. FILTER IN tone-filters only what the audio follower listens to, never the audible signal: turn it negative to focus on the source's lows (isolate the kick out of a busy drum track), positive to focus on its highs. It is disabled for the gate follower, which listens to triggers rather than audio.
- Rates are clock synced. The square wave rises at the start of its cycle, like a clock gate.
- **Play modes** (shape layer East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> cycles LOOP, RETRIG, ONCE): LOOP is the usual free running cycle. RETRIG restarts the cycle on every hit of the track. ONCE plays a single pass per hit and then holds: smooth shapes become envelopes of any shape (skew one for attack and decay), S&H and Seq 32 advance exactly one step per hit so the hits become the clock, and Seq DIV fires its whole sequence once per hit. RETRIG and ONCE wait at their start point until the track's first hit, and restarting the transport rewinds them. Follower shapes and the MIX and PERFORM modulators always loop.
- **Pick the active modulator** in the view map: highlight a <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF095B.svg" height="16" alt="MODULATOR"> cell and press South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> or just open the cell. Inside the MODULATOR view, hold R1 and press dpad left/right to browse the four slots directly, or hold R1 and press a face button on the shape layer (hold L1) to jump to that slot. Releasing R1 after browsing stays in the view, while a plain R1 tap still exits.
- **Hold R1 to assign**: by default (**QUICK MODULATION ASSIGN** on), while you hold R1 the dpad sets the modulation amount directly on the focused cell (coarse and fine both), so you assign in one move. On stepped destinations (STEPS, TRIGGERS, RATE, ENGINE, ALGO and the like) the coarse gesture snaps the amount between notches, each worth exactly one step of the destination at full modulation swing; fine presses still trim by 0.1 percent. West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> flips the cell between unipolar and bipolar. East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> clears the cell's assignment. Release R1 when done. If you would rather change the destination while assigning, turn **QUICK MODULATION ASSIGN** off in OPTIONS: then, while you hold R1, the dpad picks a parameter freely, and South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> plus dpad assigns the amount to the chosen one.
- The MODULATOR view is scope aware: opened from MIX it edits the MIX modulators, from PERFORM the PERFORM modulators.

## <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0803.svg" height="16" alt="PERFORM"> Macros

Twelve performance macros: M1 to M8 are sliders, M9 to M12 are momentary action buttons.

- **Tap R2**: the PERFORM view. Dpad focuses a slider, South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> plus dpad moves it. With the shape layer (hold L1), the faces fire M9 to M12, and they stay active only while held.
- **Hold North <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E38.svg" height="16" alt="north"> in PERFORM** to open the macro picker: dpad chooses any of the twelve, release confirms. That macro becomes the active one.
- **Hold R2 to assign** on any device view: focus a cell, dial the amount, West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> flips polarity, East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> clears. Release when done.
- The same hold works inside a MODULATOR view: assign a macro to a track or MIX modulator's own cells (RATE, PHASE, and the rest), so one slider can, say, sweep a modulator's speed. The one exception is PERFORM's own modulators, since they drive the macros themselves; trying it there just shows a toast explaining why.

A macro can drive dozens of parameters at once across every track.

---

## The CLEAR layer

Hold **L2** and the face buttons become:

| Face | Action |
|---|---|
| West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> | UNDO |
| North <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E38.svg" height="16" alt="north"> | REDO |
| East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> | RESET MOD: clear the current view's modulation assignments |
| South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> | RESET PARAMS: reset the current view's parameters |

The deck row shows these while L2 is down. Undo history covers parameter edits, resets, randomize, paste and scene operations. In the LOOPER view the East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> face is ERASE BUFFER instead of RESET MOD, since the looper has no modulation to clear. In the SCENES view the East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> and South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> faces become CLEAR CHAIN (unchain every scene) and CLEAR SCENE (clear the scene under the cursor).

**L2 plus R2 together randomizes the current device.** It is curated per device: on EUCLID it rolls the pattern but never PROBABILITY, RESET BEAT or Drone, and never lands on silence.

---

## Projects

Press **MENU** (or **Select+Start**): SAVE, SAVE AS, LOAD, NEW, START RECORDING, OPTIONS, QUIT. **Select** backs out one level anywhere in the menu, including text entry.

- **SAVE** overwrites after a confirm. A never saved project routes to SAVE AS.
- **SAVE AS**: left/right move the cursor, up/down cycle the character, West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> confirms, East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> deletes a character, Select or MENU cancels.
- **LOAD**: dpad chooses, West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> loads. **Hold East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> about 1.5 s on a project to delete it**, with a confirm dialog. Select or MENU backs out.
- **NEW** starts fresh after a confirm.
- Tempo is saved with the project.

**Template**: save a project, then copy it on the SD card to `/mnt/SDCARD/EUCLIDTRACK/template/template.euclidtrack`. It becomes the startup state, the NEW project state, and the target of every reset. A template is never overwritten by SAVE.

## Recording

Press MENU and choose **START RECORDING**. The app records its final stereo output, exactly what you hear, into a WAV file. Choosing it closes the menu right away and a toast confirms RECORDING STARTED, so you are back on your instrument with the tape already rolling. The menu entry flips to STOP RECORDING while recording, and the beat light next to the tempo becomes a dot with a red downbeat so you always know recording is live.

- Files land in `/mnt/SDCARD/EUCLIDTRACK/recordings/`, named after the current project plus a timestamp, like `MYTRACK_20260718_143059.wav`.
- Recordings are 16 bit, 48 kHz, and automatically normalized to a healthy level when you stop.
- Stopping also closes the menu right away, and a toast shows RECORDING STOPPED with the file name. Long names scroll back and forth so you can read the whole thing; any button dismisses the toast early.
- Stopping within 5 seconds cancels and deletes the file instead (the toast says RECORDING CANCELLED), so accidental taps leave no litter.
- Length is unbounded: record a whole set. The file is written as it goes, so even a dead battery leaves a playable WAV up to that moment.

## Options (MENU, then OPTIONS)

| Row | Does |
|---|---|
| PROJECT SETTINGS | the options saved with the project live in here. South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> opens the submenu, East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> steps back to this list (another East <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E37.svg" height="16" alt="east"> closes OPTIONS). See the table below |
| THEME | DARK or LIGHT. LIGHT inverts the whole grayscale look; accent colors stay put. Saved globally, not per project |
| CRT | OFF (default), LOW, MEDIUM or HIGH: an old-monitor look. LOW adds scanlines; MEDIUM adds a color mask and a short glowing trail behind anything that moves; HIGH makes both stronger, with a longer trail and a slight color bleed. Drawn by the Brick's graphics chip, so the row only shows when the app runs that way (the default) |
| KEEP BPM ON LOAD | when on, loading a project or starting a new one ignores the project tempo and keeps the current one. Handy with the LOOPER, so a captured loop stays in sync as you switch or start projects during a set |
| LOAD QUANTIZE | OFF, or 4 / 8 / 16 beats. **Default 8.** With the transport playing, a project LOAD or NEW is held and drops in on the next downbeat on that grid, with a countdown over your work, so the incoming project lands in time. OFF, or the transport stopped, loads at once |
| QUICK MODULATION ASSIGN | **on by default.** While you hold the assign shoulder (R1 for a modulator, R2 for a macro), the dpad sets the amount directly on the parameter you last focused; coarse and fine still apply, and the destination stays put. Turn it off if you would rather move the dpad across parameters to pick a destination first, then adjust with South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> plus dpad |
| SWAP FACE KEYS | **off by default.** Swaps X with Y and A with B on a gamepad's face buttons. The Brick's built-in controls are fixed, so this has no effect here; it is a desktop-gamepad option that rides in the same list |
| STICKS AS MACROS | **off by default, and only shown on the Brick Pro or Smart Pro.** It drives the analog sticks, which the original Brick does not have, so the row is hidden on the original Brick (on desktop it appears when a gamepad is connected). Turns the two sticks into live macro controls, like two XY pads: the left stick offsets MACRO 1 (X) and MACRO 2 (Y), the right stick offsets MACRO 3 (X) and MACRO 4 (Y), and clicking a stick fires MACRO 9 (left) or MACRO 10 (right). The offset is momentary, springing back to the macro's set value as the stick recenters, and it applies in every view. A bipolar macro takes the full swing either side of center; a unipolar one takes the stick's distance from center |
| PREVIEW PARAM ON FIRST EDIT | when on, the first tweak of a cell only reveals its value instead of changing it. Now remembered on the device rather than per project, so it follows you across every project and boot |
| ANALOG FILTER | **off by default.** When on, the lowpass ladder runs in a more analog mode where the filter poles sag and recover with the signal, for a small CPU cost. Leave it off for the cleaner, cheaper filter |

### Project settings (OPTIONS, then PROJECT SETTINGS)

Everything in this submenu is saved with the project (a template project carries its values into every new project).

| Row | Does |
|---|---|
| PITCH MOD RANGE | how far modulation can push pitch: about 1.7 octaves, or the full range |
| EUC PITCH S&H DELAY | a tiny wait before each hit samples its pitch, so modulation has settled first. Pure utility: mostly you won't need to touch the default value |
| 2x MOD RANGE | **off by default.** Doubles every modulation contribution, LFOs and PERFORM macros, both unipolar and bipolar. On, a full assignment reaches twice as far: a unipolar modulator sweeps a parameter's whole range (0% to 100%) instead of stopping at the midpoint. It also doubles the PITCH MOD RANGE, and that row's label updates to match (±1.67 becomes ±3.33 oct, FULL becomes FULL ×2). Bipolar modulators that already reached both rails clamp harder when this is on. Leave it off to keep older projects sounding the same |
| MOD SMOOTHING | SMOOTH is the classic gliding response, where every modulator eases into its new value. FAST makes stepped modulation, like Seq32 or Square, snap between values on HARMONICS, TIMBRE, MORPH and CUTOFF |
| DIRT NOISE T1 to T4 | one row per track. TAPE/VINYL is the classic baked loops. WHITE/PINK is generated noise that opens with the track signal instead: white noise on the negative side of Dirt, pink on the positive |
| LPF FLAVOR T1 to T4 | one row per track: which filter serves the FILTER TYPE range. LADDER is the modern lowpass, covering the bottom of the range and crossfading into the classic filter for bandpass and highpass. POLIVOKS runs the classic filter across the whole range instead, lowpass included, and is a little cheaper to run |

Everything else lives on the main OPTIONS list. THEME, CRT, QUICK MODULATION ASSIGN, SWAP FACE KEYS, LOAD QUANTIZE, STICKS AS MACROS, PREVIEW PARAM ON FIRST EDIT, and ANALOG FILTER are saved globally, across every project and boot. KEEP BPM ON LOAD is the exception: session only, always off at boot and never written to disk, so you flip it on by hand each time you want it for a live set.

---

## Tips

- The randomizer (L2 plus R2) plus undo (West <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E35.svg" height="16" alt="west"> with L2 held) is a fast idea machine: roll, listen, undo, roll again.
- DRIFT's FEEDBACK above 85 percent self sustains forever. Park a drone track into it, gate the track off, and play over the wall of sound.
- Set STEPS to Drone and modulate VELOCITY with a slow LFO for evolving pads that breathe on their own.
- An LFO on SHIMMER AMT morphs the shimmer choir while it blooms.
- The map plus copy chords make sound design fast: build one great track, hold Select, copy the whole row, paste it onto another track, then vary.

## Troubleshooting

- **Rare tiny audio crackle, about once a minute**: this is the device's wifi radio interrupting audio. Turn wifi off in the system settings when recording or performing.
- **No sound**: check the transport (tap START), the track gates (hold START and look at the bottom row), TRIGGERS on the EUCLID view (a pattern with zero hits plays nothing), MUTE on the mixer (MIX view, hold L1: the faces show MUTE or UNMUTE per track), the master volume (Utility Right plus dpad up), and DRIFT's MIX on a track that seems silent but is running.
- **While assigning a modulator or macro, the dpad changes the amount instead of letting me move to another parameter** (or the opposite): that is the **QUICK MODULATION ASSIGN** option (OPTIONS, on by default). On, the dpad adjusts the amount on the focused parameter while you hold R1 / R2. Off, the dpad moves across parameters to pick a destination first, then South <img src="https://raw.githubusercontent.com/boorch/euclidtrack-pak/main/.github/icons/uF0E34.svg" height="16" alt="south"> plus dpad adjusts. Set it to whichever workflow you prefer.
- **A project loads (or a new project appears) only after a wait, or only on the beat** (or the opposite, it loads the instant I pick it): that is **LOAD QUANTIZE** (OPTIONS). With the transport playing and it set to 4 / 8 / 16, a LOAD or NEW is held until the next downbeat on that grid, so it lands in time, and a countdown shows meanwhile. Set it to OFF, or stop the transport, for an immediate load.
- **Stuck or strange state**: quit via MENU and relaunch. Projects are safe on the SD card once saved.

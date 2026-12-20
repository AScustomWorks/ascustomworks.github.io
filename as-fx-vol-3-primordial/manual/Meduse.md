*Méduse* is an octaver for bass and guitar: it adds one note an octave below what you play, and another two octaves below.
Use it for a fuller bass, a synth-like sub, or a deep fuzz.
It also sends the pitch, gate and envelope of your playing as CV, so you can play a synth from your bass or guitar.

- **DRY**: the level of your own signal, from Off to +6 dB.
- **-1 OCT**: the level of the note one octave below, from Off to +6 dB.
- **-2 OCT**: the level of the note two octaves below, from Off to +6 dB. The three level knobs are at 0 dB at their center: there the octaves sit at about the same level as your dry signal.
- **TONE**: how bright the octaves are, from 0% (dark and round) to 100% (bright, with more edge). It follows the note you play, so the sound stays the same on high and low notes.
- **SENSE**: how loud you have to play for the octaves to sound, from -66 dB to -24 dB. Below that level the octaves are silent, so they don't follow hand noise or fading notes. Turn it up if the octaves stutter between notes; at the left end it's Off and the octaves always sound. The LED at the top lights while the octaves are open. The dry signal is never cut.
- **MODE**: the voice of the octaves.
  - **CLASSIC**: the sound of an analog octave pedal, made from your own signal. It keeps the character of your instrument.
  - **WAVE**: a clean synth wave that follows your notes. Press the button next to the wave icons to choose **Saw** (left LED) or **Square** (right LED, the default). The LEDs only light in WAVE.
- **RANGE**: **BASS** or **GUITAR**, to match the notes of your instrument. With the wrong range the octaves can jump or miss notes.

##### CV inputs

The jacks under **DRY**, **-1 OCT** and **-2 OCT** control their levels: 10V covers the whole range of the knob, added to its position.
Patch an envelope or an LFO here to fade the octaves in and out.

##### Octave outputs

**-1 OUT** and **-2 OUT** send each octave on its own, in mono, at a fixed level (after TONE and SENSE).
The knobs don't change them, so you can send an octave to its own chain, for example a distortion or a filter.
To take that octave out of the main mix, turn its knob down.

##### CV outputs

- **PITCH**: the note you play, at 1V/octave (0V = C4). It changes only when a new note starts.
- **GATE**: HIGH while a note sounds, LOW when it stops or when you mute the string. Each new note drops it for a moment, so envelopes start again.
- **ENV**: the level of your playing, 0V to 10V.
- **TRIG**: a short trigger at the start of each note.

Patch PITCH to a synth oscillator and GATE to its envelope to play the synth with your instrument.
The CV comes a little after the note (around 30 to 50 milliseconds on bass, less on guitar), enough time to find the right pitch.

##### Inputs and outputs

The **L** and **R** inputs (marked **I**) take your signal.
With only L connected, both channels get your mono signal.
The **L** and **R** outputs (marked **O**) are the stereo output, with your dry signal and the octaves.

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.

##### Settings

Right-click the panel to choose:

- **"Filter"**: the character of TONE.
  - **"Smooth"** (the default): rounder, also with TONE all the way up.
  - **"Dirty"**: grittier and brighter, like the first analog octavers.
- **"Filter env (Wave)"**: **"Off"** (the default), **"Soft"**, **"Mid"** or **"Deep"**. In WAVE, each note opens the tone and then closes it, for a synth bass "wow". Deep is the strongest.
- **"Pitch CV"**: how the PITCH, GATE and TRIG outputs follow your playing.
  - **"Notes"** (the default): one trigger and one pitch per note.
  - **"Legato (slides, vibrato)"**: PITCH also follows slides, bends and vibrato inside a note.
  - **"Fast (TRIG at the attack, PITCH follows)"**: GATE and TRIG come right at the attack, and PITCH a moment later. Use a short slew or attack on the synth so you don't hear the previous note. Strummed chords trigger at every strum.

##### Notes

*Méduse* works with one note at a time, like any octaver.
With chords the octaves get confused.
Play cleanly, mute the strings you don't play, and use the neck pickup for the steadiest tracking.

Put *Méduse* before distortion: it follows a clean signal better.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.
If the octaves stutter or cut, adjust SENSE first.

- **Classic Sub**: an analog octave below your bass, at the same level as the dry signal.
- **Synth Bass**: a bright square-wave synth bass with a little of your dry signal underneath.
- **Deep Sub**: one and two octaves below with a dark tone, for a huge low end.
- **Guitar Octave**: an analog octave below your guitar, for baritone or bass-like lines.
- **Organ**: your guitar with soft octaves below, for an organ-like sound.
- **Octave Fuzz**: a bright, gritty square octave for a fuzz sound. SENSE is high so it cuts cleanly between notes.
- **Saw Bass**: a saw-wave synth bass that opens with each note (Filter env at Mid), with a little of your dry signal underneath.
- **Saw Growl**: saw octaves one and two below, gritty, with a deep sweep on every note (Filter env at Deep).

#### Starter tips

For a classic octave bass, load Classic Sub and set the -1 OCT level by ear.

For a synth bass, load Synth Bass or Saw Bass, and try the other settings of **"Filter env (Wave)"** to change how much each note opens.

#### Expert tips

Patch -1 OUT to a distortion and mix it back with the main output: the octave gets the grit while your dry bass stays clean.

Patch PITCH and GATE to a synth voice and blend it with *Méduse*'s output, to double your bass line with a synth.

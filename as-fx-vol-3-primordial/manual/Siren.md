*Sīrēn* is a pitch shifter for bass, guitar and any single-note sound.
It can hold a fixed interval, like an octave up or a fifth for harmonies, or sweep the pitch with an expression pedal, from your normal note up or down to the interval.

- **INTERVAL**: the interval of the effect: -12, -7, -5, -2, 0, +2, +5, +7 or +12 semitones (an octave, a fifth, a fourth and a whole step, down or up). The LEDs next to it show the interval you hear: red below 0, yellow at 0, green above.
- **PEDAL**: the position of the expression pedal in PEDAL mode, from 0% (heel, your normal note) to 100% (toe, the full interval). In STATIC mode it does nothing.
- **GLIDE**: how smoothly the pitch moves to a new interval, from 0 to 1 second. At 0 the change is almost instant; turn it up for slow, sliding changes.
- **MIX**: the balance between your dry signal and the shifted one, from 0% to 100%. At 100% you hear only the shifted signal; around 50% you get the two together, for octaves and harmonies.
- **MODE**: how the interval is used.
  - **STATIC**: the pitch stays fixed at INTERVAL. Use it for octaves, harmonies and to tune down or up without retuning your instrument.
  - **PEDAL**: PEDAL sweeps the pitch from your normal note (heel) to INTERVAL (toe), like a pitch-bend pedal. Choose a negative INTERVAL to sweep down.
- **FEEL**: **SMOOTH** gives the cleanest sound; **TIGHT** answers faster to your playing, with a slightly rougher sound. See Notes for the delay of each one.

While the pitch moves between two positions of INTERVAL (with the pedal, GLIDE or the INT input), the two nearest LEDs light up, the brighter one closer to the pitch you hear.

##### CV inputs

- **INT**: transposes the interval, at 1V/octave (1V = 12 semitones), added to INTERVAL. It's rounded to whole semitones and accepts any semitone, not only the ones on the knob, from -12 to +12 in total. With INTERVAL at 0 it transposes by exactly the voltage you send. Patch a sequencer here, with a little GLIDE, for melodies and harmonies that change with the song.
- **EXP**: moves the pedal in PEDAL mode, from 0V (heel) to 10V (toe), added to the PEDAL knob. Patch an expression pedal module, an envelope or an LFO here.

##### FX OUT

**FX OUT** sends only the shifted signal, in mono and at a fixed level: MIX doesn't change it.
Use it to send the octave or the harmony to its own chain, for example to a distortion, while the main outputs carry your dry signal with MIX at 0%.
It fades out when *Sīrēn* is bypassed.

##### Inputs and outputs

The **L** and **R** inputs (marked **I**) take your signal.
With only L connected, both channels get your mono signal.
The **L** and **R** outputs (marked **O**) are the stereo output.
Both channels are shifted together, so the stereo image stays in place.

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.

##### Settings

Right-click the panel to choose the **"Engine"**:

- **"Sync (single notes)"**: the default. It follows the note you play and shifts it cleanly, on bass and on guitar, with no range to set.
- **"Rotating (first engine)"**: a simpler shifter with its own grainy, chorus-like character. On chords it turns glitchy, which can be a creative effect.

The output goes briefly to your dry signal while the engine changes.

##### Notes

A pitch shifter needs a moment to hear your note, so the shifted signal comes slightly after the dry one.
With SMOOTH, the delay is around 30 to 45 milliseconds for an octave up on the low notes of a bass, and around 50 to 70 milliseconds for an octave down.
TIGHT cuts it by about a third.
On guitar it's about half, and on higher notes it's only a few milliseconds.

*Sīrēn* works best with one note at a time.
Chords work too, but the result is rougher, especially with large intervals.

When the interval is 0 (the heel of the pedal, or INTERVAL at 0), *Sīrēn* passes your dry signal with no delay.

For an octave with distortion, put *Sīrēn* before the distortion: it follows a clean signal better, and the distortion blends the two into a single, thick sound.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.

Fixed intervals:

- **Octave Up**: only the octave above, ready to send to a distortion.
- **Sub Thickener**: a quiet octave below under your dry signal, for a fuller bass or guitar.
- **12-String Shimmer**: a soft octave above your guitar, like a 12-string.
- **Fifth Harmony**: a fifth above, blended with your note, for a power chord sound from single notes.
- **Fourth Below**: a fourth below, blended with your note, for darker harmonies.
- **Whole Step Down**: your instrument a whole step lower, without retuning.
- **Whole Step Up**: your instrument a whole step higher, to play a song in another key.

Pedal sweeps (move PEDAL, or patch the EXP input):

- **Octave Dive**: dives an octave down.
- **Fifth Rise**: rises a fifth, for melodic sweeps.
- **Whole Step Bend**: a whole-step bend, like bending a string.
- **Siren Wail**: an octave sweep with a long glide. Patch a slow LFO to EXP for a siren sound.

Character:

- **Glitch Octave**: the Rotating engine with an octave up, for grainy, glitchy textures.

Classic styles:

- **Bass Octave Blend**: your bass plus an octave above, for two-piece rock bands.
- **Fake Bass**: a guitar an octave down standing in for a bass, like a garage-rock duo.
- **Octave Scream**: an octave-up pedal sweep for solos, from 90s rap metal.

#### Starter tips

For an octave fuzz on bass, load Octave Up, set MIX to 0% and patch FX OUT to a distortion: mix the distortion's output with *Sīrēn*'s main output in a mixer.

For pitch-bend pedal sounds, load Octave Scream or Octave Dive and patch an expression pedal module, or an envelope, to EXP.

Use Whole Step Down to play along with songs tuned lower than your instrument.

#### Expert tips

Patch a sequencer to INT with INTERVAL at 0 and MIX at 50% for harmonies that follow the chords of the song.

Patch an envelope follower to EXP in PEDAL mode, so the pitch rises as you play harder.

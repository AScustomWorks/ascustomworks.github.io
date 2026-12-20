*Monolith* is a stereo fuzz with three classic voices: the thick, sustaining wall of a two-stage muff, the dynamic, sputtering buzz of an old germanium fuzz, and the bright octave-up fuzz.
It can keep your low end clean for bass and synth bass, and its gate silences the noise between notes.

- **FUZZ**: how hard the signal hits the fuzz. Turn it up for more distortion, sustain and volume, like a real fuzz pedal: low settings are quieter and cleaner, and from about the middle up the volume levels off as the fuzz saturates. A hotter input signal saturates sooner, so it doesn't get louder.
- **TONE**: in Muff mode, turn left for a bassy sound and right for a bright one; the center has the classic scooped midrange. In Face and Octave modes, TONE goes from dark (left) to bright (right).
- **BIAS**: changes the character of the clipping. Center is the classic sound of each mode. Away from the center the fuzz gets rougher and more uneven. In Face mode, turning left *starves* the fuzz: notes break up and sputter as they fade, like a dying battery. In Octave mode the octave is purest at the center; turning either way lets more of the original note through.
- **LEVEL**: the output volume of the effect. At the center it's a little louder than the bypassed signal, like a real fuzz pedal; fully left is silent, fully right is +6 dB.
- **BLEND**: replaces the low end of the fuzz with your clean low end, below the X-OVER frequency. At 0 you hear the full fuzz; at 100% the lows are fully clean and the highs fully fuzzed. The fuzz still gets your whole signal, so the low notes keep driving it. The LED next to X-OVER lights while BLEND is above 0.
- **X-OVER**: where the clean lows end and the fuzz begins, from 60 Hz to 500 Hz. It only works with BLEND above 0.
- **GATE**: silences the output when you stop playing. Fully left is Off. Turn it right to raise the threshold, from -80 dB to -20 dB below 5V. The LED next to it lights while the gate is open.
- **MODE**: picks the voice. **M** (Muff) is two fuzz stages in a row: thick, smooth and long sustain, fuzzy even at low FUZZ settings. **F** (Face) is a single germanium-style stage: rawer, and it cleans up when you play softly or turn your source down. **O** (Octave) adds an octave above the note, best heard on high notes with TONE turned up. Switching fades out and back in, with no clicks.

##### Inputs and outputs

FUZZ, TONE, BIAS and BLEND each have a CV input linked to their knob.
Each voltage adds to its knob.

- FUZZ, TONE and BLEND: 10V covers the whole range.
- BIAS: ±5V covers the whole range.

A trigger at the **MODE** input moves the switch to the next mode: Muff, Face, Octave and back to Muff.

The **L** and **R** inputs (marked **I**) take your signal.
With only L connected (marked **MONO**), both channels get your mono signal.
The **L** and **R** outputs (marked **O**) are the stereo output.

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.

##### Settings

Right-click the panel to set:

- **"Oversampling"**: **2x**, **4x** (default) or **8x**. Higher settings keep the high notes cleaner and free of harsh artifacts, but use more CPU. Use 2x if you run many copies of *Monolith*.

##### Notes

The gate listens to your clean input, before the fuzz.
Set it just above the noise of your source, so it closes between notes but doesn't cut their tails.

BLEND and the gate work together: the gate also silences the clean lows.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.

Vintage sounds:

- **Sixties Fuzz**: the bright, buzzy germanium fuzz of the mid-sixties.
- **Starved Sputter**: a starved fuzz whose notes break up and sputter as they fade.
- **Classic Sustain**: the thick, scooped muff sound with long sustain.
- **Octave Lead**: a clean octave-up fuzz for leads.

Modern sounds:

- **Bass Fuzz Blend**: muff fuzz on top of a clean, solid low end, for bass.
- **Doom Wall**: the darkest, heaviest setting, with a gate for tight stops.
- **Gated Stoner**: thick fuzz with a tight gate for sharp, choppy riffs.
- **Octave Bass Synth**: octave fuzz with clean lows, great on synth bass.
- **Acid Grit**: a gritty fuzz with clean lows, made for squelchy acid bass lines.
- **Velcro Gate**: a fully starved, gated fuzz whose notes tear apart.

Classic styles:

- **Psychedelic Octave**: the octave fuzz of late-60s psychedelic solos.
- **Singing Sustain**: a long, singing sustain for slow, emotional rock solos.
- **60s Riff Buzz**: the thin, buzzing fuzz of mid-60s rock riffs.
- **Duo Bass Split**: the split bass rig of two-piece rock bands: octave fuzz on top, clean bass underneath, so one bass sounds like guitar and bass together.

#### Starter tips

On bass, start with Bass Fuzz Blend and move X-OVER until the low notes feel solid but the fuzz still cuts through.

On a TB-303 style bass line, try Acid Grit or Octave Bass Synth and play with TONE while the line runs.

If the fuzz hisses between notes, turn GATE up slowly until the hiss is gone.

Send a slow LFO to BIAS in Face mode for a fuzz that keeps changing its grit.

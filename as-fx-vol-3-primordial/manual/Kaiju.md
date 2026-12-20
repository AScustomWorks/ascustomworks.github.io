*Kaiju* is a stereo distortion with three voices: a warm overdrive, a biting distortion and a modern high gain, plus a *chainsaw* voice for Swedish death metal.
It shapes the sound like an amp, with TIGHT before the distortion and BASS, MID and TREBLE after it.
It can keep your low end clean for bass and synth bass, and its gate silences the noise between notes.

- **DRIVE**: how hard the signal hits the distortion. Turn it up for more distortion, sustain and volume, like a real pedal: low settings are quieter and cleaner, and near the top the volume levels off as the distortion saturates (in OD it keeps rising, since OD mixes the clean signal with the driven one). A hotter input distorts sooner: with a quiet source the first part of the knob stays almost clean.
- **TIGHT**: removes low end before the distortion, from Off (fully left) up to 400 Hz. Big lows make the distortion muddy; take them out first and each note sounds clear and the palm mutes sound tight. Use BASS to bring back the weight afterwards.
- **BASS**, **MID** and **TREBLE**: tone controls after the distortion, from -12 dB to +12 dB. At the center they are flat. Moving them changes the volume a little, as on an amp.
- **LEVEL**: the output volume of the effect. At the center it's a little louder than the bypassed signal, like a real distortion pedal; fully left is silent, fully right is +6 dB.
- **BLEND**: replaces the low end of the distortion with your clean low end, below the X-OVER frequency. At 0 you hear the full distortion; at 100% the lows are fully clean and the highs fully distorted. TIGHT doesn't touch the clean lows, so you can tighten the distortion and keep a full bottom. The LED next to X-OVER lights while BLEND is above 0.
- **X-OVER**: where the clean lows end and the distortion begins, from 60 Hz to 500 Hz. It only works with BLEND above 0.
- **GATE**: silences the output when you stop playing. Fully left is Off. Turn it right to raise the threshold, from -80 dB to -20 dB below 5V. The LED next to it lights while the gate is open.
- **MODE**: picks the voice. Switching fades out and back in, with no clicks.
	- **OD** (overdrive): smooth, with a midrange push. Part of your clean signal stays in, so it reacts to how hard you play and cleans up when you play softly.
	- **DS** (distortion): one hard clipping stage with the mids forward. Raw bite that cuts through a mix, and the notes in a chord stay clear.
	- **HI·G** (high gain): three stages in a row, like a modern metal amp. Long sustain, tight lows and scooped mids. In the context menu you can change it to the *Chainsaw* voice (see Settings).

##### Inputs and outputs

The CV input next to the MODE switch, linked to DRIVE, adds its voltage to the DRIVE knob: 10V covers the whole range.

A trigger at the CV input on the other side of the switch moves it to the next mode: OD, DS, HI·G and back to OD.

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

- **"Oversampling"**: **2x**, **4x** (default) or **8x**. Higher settings keep the high notes cleaner and free of harsh artifacts, but use more CPU. Use 2x if you run many copies of *Kaiju*.
- **"High gain voicing"**: **Modern** (default) or **Chainsaw**, for the HI·G position. *Chainsaw* is the buzz-saw sound of Swedish death metal: two hard clipping stages followed by huge peaks in the lows and the upper mids, with hollow mids between them. It only changes the sound when MODE is on HI·G, and it is saved with the patch.

##### Notes

The gate listens to your clean input, before the distortion.
Set it just above the noise of your source, so it closes between notes but doesn't cut their tails.
HI·G and Chainsaw add a lot of gain, so they also bring up the noise of your source: they usually need the gate.

BLEND and the gate work together: the gate also silences the clean lows.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.

Guitar:

- **Edge of Breakup**: almost clean; it breaks up when you dig in.
- **Blues Crunch**: a warm overdrive with the mids forward.
- **Tight Lead Boost**: a strong, tight overdrive for solos.
- **Classic Rock Crunch**: the crunchy distortion of classic rock rhythm parts.
- **Punk Buzz**: a bright, buzzing distortion for fast power chords.
- **Grunge Wall**: full distortion with heavy lows and scooped mids.
- **Modern Metal Rhythm**: tight, scooped high gain with a gate, for rhythm parts.
- **Djent Chug**: very tight lows and a hard gate, for dry palm-muted riffs.
- **Smooth Lead Sustain**: high gain with the mids forward, for singing leads.
- **Chainsaw Crust**: the chainsaw voice at medium gain, for crust punk.

Bass and synth bass:

- **Bass Grind Blend**: distortion on top of a clean, solid low end.
- **Acid Bass Bite**: a biting overdrive with clean lows, made for TB-303 style bass lines.

Classic styles:

- **Doom Riff**: the dark, heavy distortion of early-70s doom metal.
- **Bass Roar**: the growling, mid-heavy distorted bass of 80s speed rock.
- **Thrash Rhythm**: the tight, scooped rhythm of 80s thrash.
- **Chainsaw**: the full chainsaw sound of early-90s Swedish death metal.

#### Starter tips

Start with DRIVE at the center and pick the mode first; then shape the sound with TIGHT and the tone controls.

If the low notes sound muddy, turn TIGHT up until they are clear, then add BASS back.

On bass, start with Bass Grind Blend and move X-OVER until the low notes feel solid but the distortion still cuts through.

If the distortion hisses between notes, turn GATE up slowly until the hiss is gone.

In front of an amp simulator like *Prometheus*, match the mode to the amp's gain.
HI-GAIN (and its Chainsaw voicing) already has all the distortion you need: use it into a clean amp, or keep the amp's gain low, or the two distortions pile up into a compressed, muddy sound.
DIST works into a clean or slightly crunchy amp.
OD can also push an amp that is already distorting: keep DRIVE low, turn LEVEL up and raise TIGHT, so it tightens the low end and drives the amp harder without adding much distortion of its own.

#### Expert tips

Patch an envelope or a slow LFO to the DRIVE CV for a distortion that grows with the note or with the phrase.

Send a clock divider to the MODE CV to switch voices on every bar.

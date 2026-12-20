*Tide* is an automatic slow volume swell.
Every time you pick a note or strum a chord, it fades the sound in from silence, like turning up a guitar's volume knob after each note.
The attack disappears and the note blooms in, for violin-like lines and ambient pads.

Only new attacks start a swell: hammer-ons, pull-offs and slides keep flowing without a new fade-in.
A strummed chord gives one swell, not one per string.

- **SWELL**: how long each fade-in takes, from 30 milliseconds to 4 seconds. Short times soften the attack; long times turn every note into a slow pad.
- **CURVE**: the shape of the fade-in. At the center it rises evenly. Turn it left for a quick start that slows down at the end; turn it right for a slow start that rises at the end, the most violin-like.
- **DEPTH**: where each swell starts. Fully right (the default) starts from silence. Turn it left to start from a lower volume instead, keeping some of the attack. Fully left, there is no swell at all.
- **SENSE**: how clear an attack has to be to start a swell. At the center it works for most playing. Turn it left if you get extra swells on strums or ringing chords; turn it right if soft notes don't start a swell.
- **LEVEL**: the output volume. At the center the level doesn't change; fully right it's twice as loud, fully left it's silent.

The LED at the top follows the volume: it goes dark on each new attack and brightens as the swell rises.

##### Inputs and outputs

- The **L** and **R** inputs (marked **I**) take your signal. With only L connected, both channels get your mono signal.
- The **L** and **R** outputs (marked **O**) are the stereo output.
- **TRIG**: a trigger here starts a swell, and *Tide* stops listening for attacks while the cable is connected. Patch a clock or a sequencer's gate for swells exactly on the beat, or a drum hit to make a pad swell after every kick.
- **SWELL**: control voltage for the SWELL time. It adds to the knob: positive voltages make the swells longer, negative ones shorter.
- **ENV**: the swell itself as a voltage: it drops on each new attack and rises to 10V as the swell ends. Use it to open a filter, raise a reverb or move any other module along with each swell.

*Tide* delays your sound very slightly, so the start of every note is already silenced when it arrives.
You won't hear the delay when you play, but keep it in mind if you mix *Tide* with the dry signal.

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.
If a preset misses notes or adds swells, adjust SENSE first.

- **Soft Fade-In**: short swells with a quick start, to soften every note.
- **Half Swell**: starts from a lower volume instead of silence, so a little of the attack stays.
- **Attack Softener**: very short and shallow, it only rounds off the pick.
- **Chord Swells**: slow swells for strummed chords, less sensitive so each chord gives one swell.
- **Fingerstyle**: more sensitive, for soft fingerpicked notes, starting from a lower volume.
- **Bass Swell**: medium swells for bass, less sensitive to avoid extra swells.
- **Ambient Pads**: long, slow swells that turn any part into a pad.
- **Long Bloom**: the longest swells, for very slow, floating textures.

Classic styles:

- **Violin Swells**: the violin-like volume swells of 70s blues-rock guitar.
- **Organ Swells**: the organ-like swells of 80s rock guitar instrumentals. Add a delay after *Tide* to complete the sound.

#### Starter tips

Pick clearly and let each note ring: *Tide* follows your attacks, so a clear pick gives the most reliable swells.
Very fast passages don't swell every note; *Tide* works best with notes and chords that have some room between them.

Put a delay or a reverb after *Tide*: the swells blend into each other and the sound becomes a pad (try *Facsimile* or *Rainfall*).

#### Expert tips

Patch ENV into the mix of a reverb, so each note swells into more reverb.

Send a slow LFO to the SWELL input to vary the length of the swells as you play.

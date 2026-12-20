*Vapour* is a stereo shimmer reverb: a hall reverb with two pitch shifters inside its tail.
Each time the sound goes around the reverb, part of it comes back shifted by interval **A** or **B**, so the tail climbs in octaves, fifths or any interval you choose, like a choir or an organ rising out of your notes.
Freeze the tail for endless pads, and watch the branches of the shimmer grow on the screen.

##### The reverb

- **DECAY**: how long the tail lasts, from 0.2 seconds to 40 seconds. The center is about 4.5 seconds.
- **SIZE**: the space, **R** (Room), **H** (Hall) or **C** (Cathedral). Switching fades the reverb out and back in, with no clicks; the old tail is cut.
- **PRE-DELAY**: a pause before the reverb starts, from 0 to 200 milliseconds. A little pre-delay keeps your notes clear in front of the tail.
- **MOD**: slow movement inside the tail, from 0% to 200%. 100% (center) is the normal amount; more gives a lusher, chorus-like tail, less a stiller one.
- **LP**: removes highs from the reverb, from 1 kHz up to Off (fully right).
- **HP**: removes lows from the reverb, from Off (fully left) up to 500 Hz.
- **MIX**: the balance between your dry signal and the reverb. At 100% you only hear the reverb, which is what you want when *Vapour* sits in a send. The volume stays even as you turn it.

LP and HP only shape the reverb; your dry signal is not touched.

##### The shimmer

- **SHIMMER**: how much of the tail comes back pitch-shifted on each pass. At 0% *Vapour* is a plain hall reverb. Turn it up and the shifted copies grow into a rising, glowing tail.
- **INTERVAL A** and **INTERVAL B**: the two shift intervals, from -24 to +24 semitones. The defaults are +12 (an octave up) and +7 (a fifth up). Negative intervals make the tail fall instead of climb. The screen shows both values at the bottom.
- **BLEND**: the balance between A and B. At the center both shifters work at full strength; turn it left for only A, right for only B.
- **TONE**: how bright the shimmer is, from 1 kHz to 12 kHz. Each pass goes through this filter, so turning it left also stops the tail from climbing too high.
- **BLOOM**: lets the shimmer step back while you play. At 0% the shimmer starts with your notes; turn it up and the shimmer fades while the input is loud and blooms in the tail when you stop.

##### Shaping the steps

- **RISE**: the time between one shimmer step and the next, from 0 to 2 seconds. At 0 the tail climbs smoothly; turn it up and each step arrives later, like a staircase you can hear.
- **RAMP**: makes the steps speed up (left, *Faster*) or slow down (right, *Slower*) as time passes after each attack. It only works with RISE above 0, and it needs attacks: with a steady sound it does nothing.
- **OFFSET**: after each attack, holds back one of the shifters for up to 1 second. Right of center B comes in later, left of center A does. Use it to hear the two intervals arrive one after the other.
- **SPREAD**: moves A towards the left channel and B towards the right. At 0% both are spread across the stereo field.
- **SMEAR**: blurs the shifted copies, so the shimmer sounds less like a pitch shifter and more like a soft, washed cloud.
- **DUCK**: lowers the whole reverb while you play, up to 24 dB, and brings it back when you stop. Fully left is Off. BLOOM only lowers the shimmer; DUCK lowers everything.

##### Freeze

Press **FREEZE** (it stays lit) or send a gate to its input to hold the tail.
While frozen, new sound doesn't go into the reverb: you can keep playing over the held tail.
The shimmer stops too, so the frozen sound stays where it is: DECAY and the shimmer controls do nothing while frozen, but MIX, LP, HP, MOD and DUCK still shape what you hear.
Release FREEZE and the tail decays as usual.

Press **INFINITE** (its light turns on) or send a gate to its input to let the shimmer keep working inside the frozen tail: the held sound keeps climbing in steps, an endless staircase.
INFINITE only acts while FREEZE is on.
The level stays steady, and the shimmer is held below 25% so the frozen tail doesn't fill up with highs.

##### Inputs and outputs

The CV inputs carry the name of their control:

- **DECAY**, **SHIMMER**, **MIX**, **BLEND**, **RISE** and **SMEAR** add their voltage to the knob: 10V covers the whole range.
- **TONE** and **LP** follow 1V/octave: +1V moves the filter one octave up. The result always stays inside the knob range.
- **FREEZE** and **INFINITE** take a gate: HIGH holds it on, as if you pressed the button. The gate and the button work together: either one turns it on.

The **L** and **R** inputs (marked **I**) take your signal.
With only L connected, both channels get your mono signal.
The **L** and **R** outputs (marked **O**) are the stereo output.
The reverb is always stereo, even from a mono input.

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.
With **Trails**, the reverb tail keeps ringing after you bypass; Rack's bypass cuts it off at once.

##### The screen

The screen draws the *branches* of the shimmer: the plain reverb in warm white, and each shimmer step above or below it at its interval, from pink to ice blue as it climbs.
With SPREAD up, the branches of A lean to pink and those of B to ice blue.
It is a picture of what the settings do, drawn from the knobs and the input level, not a measurement of the sound.

- **FREEZE** lights at the top while the tail is frozen (it reads **INFINITE** when INFINITE is on), and the branches turn ice blue.
- **CLIP** lights in red when the reverb is so loud that *Vapour* has to limit it.

Right-click the panel and pick **"Screen"** to choose the view:

- **Branches**: the tree of the current settings. Turn SHIMMER, the intervals, BLEND, DECAY or RISE and watch it change.
- **Scanner** (default): the last 6 seconds, scrolling from right to left. You see each note open its branches, step by step.
- **Tunnel**: the same 6 seconds seen from the inside, with the present at the center and the past moving out to both edges.

Click the screen to pause it and look at a moment closely; a pause sign shows in the top left corner. Click again to resume.
The sound doesn't stop, and the knobs still change the tree while it is paused.

##### Settings

Right-click the panel to set:

- **"Snap intervals to semitones"** (on by default): INTERVAL A and B move in whole semitones. Turn it off for in-between intervals, for slow beating and detuned clouds.
- **"Screen"**: Branches, Scanner or Tunnel (see above).
- **"Freeze tone"**: how the frozen tail sounds over time.
	- **Natural**: the highs fade slowly, like a real frozen room.
	- **Tamed** (default): with INFINITE, the climbing steps don't pile up in the highs.
	- **Bright**: nothing fades; the frozen tail keeps all its highs.
- **"Bypass"**: **Trails** (default) or **Cut**. With Trails, the reverb stops taking new sound when you bypass, but the tail keeps ringing out over your dry signal. With Cut, the reverb fades out with the bypass.

##### Notes

With DECAY and SHIMMER at the center and MIX at 100%, every SIZE sounds about as loud as the bypassed signal.
Longer DECAY settings sound louder and shorter ones softer, because the tail itself is longer or shorter.
A reverb reacts to the notes you play, so some songs or instruments sound a little louder or softer than others.

Very long tails with a loud, sustained input can build up a lot of level.
*Vapour* gently limits the reverb so it never goes past about 12V, and the screen shows CLIP when that happens.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.

Classic shimmer:

- **Classic Shimmer**: octave and fifth up in a six-second hall, the sound most people know.
- **Octave Halo**: mostly octave up, with a touch of two octaves, for a bright halo.
- **Fifth Cloud**: a fifth and an octave-and-a-fifth, for an open, airy cloud.
- **Suspended Fourths**: a fourth and an octave, an unresolved, floating sound.
- **Small Room Sparkle**: a short room with a light, bright shimmer, for clean guitar and keys.

Deep and dark:

- **Sub Bloom**: an octave down and an octave up, blooming after the notes, for pads and bass-heavy sounds.
- **Dark Undertow**: one and two octaves down in a cathedral, dark and heavy.

Moving steps:

- **Ducked Lead Halo**: the shimmer stays out of the way while you play and swells when you stop, for solos.
- **Rising Stairs**: half-second steps you can hear climbing.
- **Accelerating Stairs**: steps that start slow and speed up after each attack.
- **Wide Split Choir**: A on the left, B on the right, B arriving a quarter second later.
- **Smeared Strings**: a blurred, string-like cathedral with extra movement.
- **Dusty Shimmer**: a dark, wobbly, lo-fi shimmer, like an old tape.

Freeze:

- **Infinite Pad**: a long cathedral with INFINITE ready. Play a chord, press FREEZE and let it climb.

Classic styles:

- **Ambient Glow**: the shimmering guitars of 80s ambient records.
- **Cosmic Organ Swell**: the huge, rising organ of modern space film scores.

#### Starter tips

Start with SHIMMER at the center and MIX around one third, then turn DECAY until the tail feels right.

Octave and fifth (+12 and +7) is the classic shimmer. For something darker, try -12 on one side.

If the shimmer gets harsh or too high, turn TONE down before you lower SHIMMER.

On guitar or vocals, turn up DUCK or BLOOM to keep your notes clear and let the shimmer fill the gaps.

#### Expert tips

Patch an LFO or a sequencer to the BLEND CV to move between the two intervals: the tail changes harmony as it climbs.

Send a gate from a sequencer to FREEZE to grab chords in rhythm, and add INFINITE for frozen chords that keep climbing.

Turn off "Snap intervals to semitones" and set A to +12.1 and B to +11.9 for a wide, slowly beating octave.

Patch an envelope to the RISE CV so the steps slow down at the end of each phrase.

Put *Vapour* after a drive like [*Kaiju*](Kaiju.md#manual) or a delay like *Facsimile* for huge, ambient lead tones.

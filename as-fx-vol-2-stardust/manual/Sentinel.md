*Sentinel* is a stereo noise gate with a transient shaper.
The gate silences or lowers your signal when it gets quiet: it removes hiss and hum between notes, tightens drums and can duck one sound under another.
The transient shaper makes the hits of each note punchier or softer, and the tails longer or shorter.

- **THRESHOLD**: the level where the gate opens, from -80 dB to 0 dB (0 dB is a 5V peak, a full-level signal). Sounds louder than THRESHOLD pass; quieter ones are lowered. Fully left is Off: the gate stays open and only the transient shaper works.
- **RANGE**: how much the gate lowers the signal while it's closed, from 0 dB (no change) to -80 dB. Fully left is Closed: total silence. Use a smaller range, like -10 dB, to lower the room sound of a drum kit without cutting it.
- **ATTACK**: how fast the gate opens, from 0.05 to 50 milliseconds. Keep it short for drums, so no hit is cut; longer times soften the start of each note.
- **HOLD**: keeps the gate open for 0 to 500 milliseconds after the signal falls below THRESHOLD, before it starts to close. It stops the gate from chattering on notes that fade slowly.
- **RELEASE**: how fast the gate closes, from 5 milliseconds to 2 seconds. Short times cut sharply; long times let the tails fade naturally.
- **MODE**: what the gate does.
  - **GATE**: a classic gate. Over THRESHOLD it opens; below it, it closes down to RANGE.
  - **EXP**: an *expander*. Instead of closing, it lowers quiet sounds gradually: the further below THRESHOLD, the more it lowers them, never more than RANGE. It sounds smoother and more natural than GATE.
  - **DUCK**: the opposite of a gate. When the signal at the **KEY** input goes over THRESHOLD, your signal is lowered by RANGE. ATTACK sets how fast it ducks and RELEASE how fast it comes back. Use it to lower music under a voice, or for the pumping sound of a bass or pad ducking under a kick.

The blue LED at the top shows the gate: it's lit when your signal passes and goes dark as the gate closes (or as DUCK lowers it).

##### Key

The gate listens to your input to decide when to open.
The **KEY** input lets another sound control it instead: connect it and the gate opens (or ducks, in DUCK mode) following that sound.
Without a cable, *Sentinel* listens to its own input.

- **LP**: cuts the high end of the sound the gate listens to, from 20 kHz down to 100 Hz. Fully right is Off. Turn it down so only a kick opens the gate.
- **HP**: cuts the low end of the sound the gate listens to, from 20 Hz up to 2 kHz. Fully left is Off. Turn it up so a kick or bass don't open the gate, for example to let only the snare through.
- **LISTEN**: sends the sound the gate is listening to (after LP and HP) to the outputs, so you can hear what the filters are doing. The LED lights while it's on. Turn it off when you're done, or you won't hear your signal.

LP and HP only change what the gate listens to, not the sound you hear.
If HP is higher than LP, *Sentinel* keeps LP a little above HP, so the gate always has something to listen to.

##### Transient shaper

The two knobs in the **TRANSIENT SHAPER** box change the shape of every note, from -12 dB to +12 dB.
At the center (0) they do nothing.

- **ATTACK**: turn it right for a stronger hit at the start of each note (more snap on drums, more pick on bass and guitar); left to soften it.
- **SUSTAIN**: turn it right for longer tails and more room sound; left to shorten them and make the sound tighter.

The transient shaper works on its own: it doesn't need the gate, and it follows your playing at any volume.
It does change the overall level: turning ATTACK or SUSTAIN up makes the sound louder, and very high settings can reach the output limit and distort.
Lower the level of the next module, or the input, to compensate.

##### External gate

A gate or clock at the **EXT GATE** input opens and closes the gate directly: HIGH opens it, LOW closes it.
THRESHOLD and the KEY input are ignored while it's connected, and EXP works like GATE; ATTACK, HOLD, RELEASE and RANGE still shape each opening.
In DUCK mode, HIGH ducks your signal instead.
Patch a sequencer's gate output here for rhythmic *trance gate* effects.

Remember that the cable itself switches *Sentinel* to external gate, even if no gate arrives: with a cable and 0V, the gate stays closed.

##### Inputs and outputs

The **L** and **R** inputs (marked **I**) take your signal.
With only L connected, both channels get your mono signal.
The **L** and **R** outputs (marked **O**) are the stereo output.
Both channels are always gated together, so the stereo image stays in place.

- **GATE**: 10V while the gate is open, 0V while it's closed. In DUCK mode it's 10V while ducking. Use it to trigger an envelope or a drum module every time the gate opens.
- **ENV**: the level the gate is listening to (after LP and HP), from 0V (-60 dB or quieter) to 10V (0 dB). Use it to make other modules follow the dynamics of your playing.

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.

##### Notes

The gate opens when the signal goes over THRESHOLD, but only closes once it falls 3 dB below it, so a note that hovers right at the threshold doesn't make it flicker.

With RANGE on Closed and a long ATTACK, the gate sounds like it opens faster than the time on the knob: most of the fade-in happens while the sound is still very quiet.

In DUCK mode on bass, very short ATTACK and RELEASE times (a few milliseconds) can click, because the level changes faster than a single wave of a low note.
Use ATTACK of 10 milliseconds or more and RELEASE of 100 milliseconds or more on bass.

*Sentinel* adds no delay to your signal.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.
The gate presets were set with signals at about 5V peak: with a quieter or louder signal, adjust THRESHOLD first.

Gate and expander:

- **High Gain Silence**: removes the hiss of a distortion or high-gain sound between notes.
- **Bass Clean-up**: a gentle expander that lowers noise and string sounds between bass notes.
- **Soft Expander**: lowers background noise smoothly, for voices and clean instruments.
- **Tight Drums**: cuts the tails between hits and adds a bit of snap.
- **Room Drums**: lowers the room sound between hits by 12 dB, without cutting it.
- **Kick Isolate**: only the kick passes. Use it to pull a kick out of a drum loop.
- **Snare Isolate**: only the snare passes.
- **Trance Gate**: a fast gate for rhythmic chopping. Patch a sequencer's gate output to EXT GATE.
- **Gated 80s Drums**: the gate stays open for a quarter second and then cuts hard. Put a reverb before *Sentinel* and connect the dry drums to KEY for the classic gated reverb drum sound.

Duck:

- **Duck Pump**: the pumping sound of a bass or pad ducking under a kick. Connect the drums to KEY.
- **Voice-over Duck**: lowers the music while someone speaks and brings it back in the pauses. Connect the voice to KEY.

Transient shaper:

- **Punchy Drums**: a stronger hit on every drum.
- **Snappy Pluck**: more pick attack and shorter tails, for bass and guitar.
- **Tighten Room**: shorter tails, less room sound on drums.
- **Soft Pick**: softer attack and a bit more sustain, for a rounder bass or guitar.
- **Big Sustain**: longer tails, for pads, guitars and ringing drums.

#### Starter tips

To clean up noise, start with THRESHOLD fully left, play, and turn it right until the noise between notes disappears but the quietest notes still pass.
If notes get cut at the end, raise HOLD or RELEASE.

Not sure between GATE and EXP? Try EXP first: it's more forgiving.

For the pumping sound, put a sustained pad or bass in the inputs, a kick in KEY, choose DUCK and set RELEASE so the sound comes back just before the next kick.

#### Expert tips

Gated reverb, the 80s way: send the drums through a long plate or hall reverb (like *Rainfall*), then into *Sentinel*, and connect the dry drums to KEY.
HOLD sets the length of the burst of reverb; turn KEY HP up so only the snare opens it.

Patch GATE into an envelope or a drum module to trigger a sound every time the kick (or any key sound) opens the gate.

In EXP mode, below THRESHOLD every 1 dB of input becomes 4 dB at the output, with a soft knee of 6 dB:

```
reduction (dB) = (THRESHOLD - level) × 3, never more than RANGE
```

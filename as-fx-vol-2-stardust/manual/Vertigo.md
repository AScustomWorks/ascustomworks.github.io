*Vertigo* is a stereo flanger with the character of analog flanger pedals: from slow jet-plane sweeps to metallic resonance.
Its through-zero mode sounds like two tape machines being slowed by hand.

- **MANUAL**: where the sweep sits. Turn left for a high, airy sweep; turn right for a low, deep one.
- **DEPTH**: how wide the sweep is. At 0 the sweep stops and MANUAL sets a fixed tone.
- **RATE**: speed of the sweep, from 0.02 Hz (almost a minute per cycle) to 10 Hz. The LED above the knob follows it. With a clock patched, RATE picks a division of the clock instead.
- **FDBK**: resonance. Center is off. Turn right for a metallic, ringing sound, left for a hollow, nasal one. Near the ends it gets intense.
- **MIX**: balance between dry and flanged signal. 50% gives the deepest effect.
- **T-ZERO**: *through-zero* mode. The sweep passes through the dry signal and creates the deep "tape flanging" cancellation.
- **LFO**: sweep shape: triangle (smooth back and forth), sine (rounder) or **S&H** (jumps to a random spot each cycle). Click the position you want.

##### Inputs and outputs

MANUAL, FDBK, DEPTH, MIX and RATE have CV inputs.
Each voltage adds to its control.
RATE follows 1V/octave; with a clock patched, it moves one division per volt.

The **ENV** input moves the sweep higher, from 0V to 10V.
Patch an envelope follower or an envelope here to make the flanger react to your playing.
Set DEPTH to 0 for a sweep that follows only the envelope.

The **L** and **R** inputs take your signal.
With only L connected (marked **MONO**), the module turns your mono signal into stereo.
The **L** and **R** outputs on the right are the stereo output.
Left and right sweep at different points of the cycle for a wide image.

##### Clock and Reset

Patch a clock into **CLOCK** and the sweep follows its tempo, staying in step with the beat.
RATE now picks how many sweeps happen per clock pulse:

- 1 sweep every 16 pulses, 1 every 8, 1 every 4, 1 every 3, 1 every 2, 2 every 3
- 1 per pulse, 2 per pulse, 4 per pulse

With a quarter-note clock, "1 every 4" is one sweep per bar of 4/4 and "1 every 16" is one sweep every four bars.
Hover over RATE to see the current choice.
If the clock stops, *Vertigo* keeps the last tempo; unplug the clock to go back to the free RATE.

A trigger at **RESET** restarts the sweep from the top, and the next clock pulse counts as the first beat.
Send it the reset of your sequencer or clock so long sweeps start on the downbeat.
The sweep glides smoothly to its new position, so there is no jump.

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.

- **Jet Sweep**: slow triangle sweep with strong resonance, the classic jet plane.
- **Gentle Sine**: a soft, rounded sweep for chords and pads.
- **Through-Zero Tape**: very slow through-zero sweep with no resonance, the tape flanging sound.

#### Starter tips

For a static "comb" tone, set DEPTH to 0 and tune it with MANUAL.
Add FDBK for a pitched, metallic ring.

On drums, try T-ZERO on with a slow RATE and MIX at 50%.

S&H with high FDBK and a fast RATE gives a robotic, stepped effect.

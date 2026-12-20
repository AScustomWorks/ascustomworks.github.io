*Tremors* is a stereo harmonic tremolo with three classic voices: the smooth throb of a photocell amp tremolo, the warm pulse of a tube bias tremolo, and the swirling harmonic tremolo of early-60s amps.
Turn up SPREAD and it becomes an auto-panner.
Patch a clock and it locks to your tempo.

- **RATE**: speed, from 0.1 Hz (10 seconds per cycle) to 15 Hz. The blue LED above it pulses with the left channel's volume. With a clock patched, RATE picks a division of the clock instead.
- **DEPTH**: how strong the effect is. At 0 the sound passes unchanged; at 100% the dips are as deep as the mode allows.
- **SPREAD**: moves the right channel's pulse away from the left. At 0 both sides pulse together (mono tremolo). At 100% one side is loud while the other is quiet: an auto-pan.
- **SKEW**: reshapes the wave. Center is even. Turn left for a slow rise and a quick drop (a swell); turn right for a quick rise and a slow fade. With the square shape, it sets how long the sound stays on versus off.
- **X-OVER**: Harmonic mode only. The frequency that splits lows from highs, from 200 Hz to 2 kHz. The red LED lights when Harmonic mode is on.
- **SHAPE**: sine (smooth), triangle (a bit more pronounced) or square (on/off chop). The square's edges are softened just enough to stay click-free.
- **MODE**: **O**pto, **B**ias or **H**armonic. Changing mode or shape crossfades, so there's no jump.

##### The three modes

- **Opto**: a lamp and a light sensor, like classic amp tremolos. The dips are smooth and slightly lazy, and the sound returns to full volume. At very fast rates the effect gets a little shallower, as a real photocell does.
- **Bias**: the pulse of a tube amp whose bias is being wobbled. It adds gentle warmth and grit in the dips and never cuts the sound out completely, even at full DEPTH.
- **Harmonic**: the lows and highs pulse against each other: as one dips, the other swells. It sounds closer to a soft phaser than to a plain volume change. X-OVER sets where the split happens.

##### Inputs and outputs

DEPTH, X-OVER, RATE, SKEW and SPREAD each have a CV input below their knob.
Each voltage adds to its knob.

- RATE follows 1V/octave: +1V doubles the speed.
- X-OVER follows 1V/octave too.
- DEPTH and SPREAD: 10V covers the whole range.
- SKEW: ±5V covers the whole range.

The SHAPE and MODE CV inputs move the switch to the next position on each trigger, and the switch on the panel moves with it.

The **L** and **R** inputs (marked **I**) take your signal.
With only L connected (marked **MONO**), the module turns your mono signal into stereo.
The **L** and **R** outputs (marked **O**) are the stereo output.

##### Clock and Reset

Patch a clock into **CLOCK** and the tremolo follows its tempo, staying in step with the beat.
RATE now picks how many tremolo cycles happen per clock pulse:

- 1 cycle every 4 pulses, 1 every 3, 1 every 2, 2 every 3
- 1 per pulse, 3 every 2, 2 per pulse, 3 per pulse, 4 per pulse

Hover over RATE to see the current choice.
RATE CV moves one step per volt.
If the clock stops, *Tremors* keeps the last tempo; unplug the clock to go back to the free RATE.

A trigger at **RESET** restarts the cycle from the top, so the first pulse lands on the beat.
Use it with the reset of your sequencer or clock.

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.
While bypassed, *Tremors* keeps counting the clock, so it comes back in time.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.

Classic sounds:

- **Classic Opto**: the amp tremolo everybody knows, medium speed and depth.
- **Vintage Harmonic**: the swirling harmonic tremolo of early-60s amps.
- **Tube Bias**: a warm, gentle tube pulse.
- **Surf Shimmer**: faster and choppier, for reverb-drenched surf guitar.
- **Slow Swell**: a slow pulse that swells up softly.
- **Stereo Auto-Pan**: the sound moves smoothly from side to side.

Extremes:

- **Helicopter Chop**: a fast, hard square chop.
- **Stutter Gate**: short bursts of sound with silence in between.
- **Square Ping-Pong**: the sound jumps from left to right.
- **Reverse Ramp**: a slow swell that cuts off suddenly, like a tape played backwards.
- **Glacial Pan**: a very slow pan, ten seconds per round trip.
- **Harmonic Drift**: a very slow harmonic sweep spread across the stereo field.
- **Low-End Throb**: the bass pulses hard while the rest of the sound stays put.
- **Bias Crush Pulse**: a gritty, square tube pulse.

#### Starter tips

On clean guitar or electric piano, start with Classic Opto and adjust RATE to the song.

For a rhythmic chop locked to your patch, patch a clock, pick the square shape and choose the division with RATE.

Harmonic mode with a low X-OVER on a full mix makes the bass breathe while the top stays steady.

Modulate SPREAD slowly with an LFO for a tremolo that drifts in and out of stereo.

Send triggers to the MODE or SHAPE CV input from a sequencer to change the character every bar.

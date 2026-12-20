*Spiral* is a stereo phaser, from the gentle swirl of a small four-stage pedal to the deep, sweeping sound of big synth phasers.
A Vibe mode adds the throbbing, liquid sound of the classic photocell vibe pedal, and a Barber mode makes the sweep rise or fall forever, like the stripes of a barber pole.

- **MANUAL**: where the sweep sits, from low and dark (left) to high and bright (right).
- **DEPTH**: how wide the sweep is. At 0 the sweep stops and MANUAL sets a fixed tone.
- **RATE**: speed of the sweep, from 0.02 Hz (almost a minute per cycle) to 10 Hz. The LED above the knob follows it. With a clock patched, RATE picks a division of the clock instead.
- **FDBK**: resonance. Center is off. Turn right for a vocal, singing sound, left for a hollow one. The volume stays about the same at either end.
- **MIX**: balance between dry and phased signal. 50% gives the classic phaser sound; 100% gives a pure vibrato.
- **STAGES**: 4, 6, 8 or 12. Fewer stages sound soft and subtle; more stages give a deeper, more dramatic sweep.
- **MODE** (**PHA** / **VIB** / **BARB**): Phase for the classic phaser. Vibe for the uneven, pulsing sweep of a photocell vibe; with 4 stages it sounds closest to the original. Barber for an endless sweep that keeps rising (or falling) and never comes back: several sweeps overlap, each one fading in at one end and out at the other. In Barber, MANUAL sets the middle of the sweep, DEPTH how wide it is, and RATE how fast it climbs; the LED follows the climb. Click the position you want.
- **DIR** (**UP** / **DOWN**): the direction of the Barber sweep. Switching it turns the sweep around without a jump. It does nothing in Phase and Vibe.
- **LFO**: sweep shape: triangle (even back and forth), sine (rounder) or **S&H** (jumps to a random spot each cycle). Click the position you want. Not used in Barber, where the sweep always climbs (or falls) at an even speed.

##### Inputs and outputs

MANUAL, FDBK, RATE and DEPTH have CV inputs.
Each voltage adds to its control.
RATE follows 1V/octave: +1V doubles the speed; with a clock patched, it moves one division per volt.

The **ENV** input moves the sweep higher, from 0V to 10V.
Patch an envelope follower or an envelope here to make the phaser react to your playing.
Set DEPTH to 0 for a sweep that follows only the envelope.

The **DIR** input turns the Barber sweep around while it is HIGH (above 1V): with DIR on UP it falls, with DIR on DOWN it rises. Patch a gate from a sequencer to switch direction in time with the music.

The **L** and **R** inputs take your signal.
With only L connected (marked **MONO**), the module turns your mono signal into stereo.
The **L** and **R** outputs on the right are the stereo output.

##### Clock and Reset

Patch a clock into **CLOCK** and the sweep follows its tempo, staying in step with the beat.
RATE now picks how many sweeps happen per clock pulse:

- 1 sweep every 16 pulses, 1 every 8, 1 every 4, 1 every 3, 1 every 2, 2 every 3
- 1 per pulse, 2 per pulse, 4 per pulse

With a quarter-note clock, "1 every 4" is one sweep per bar of 4/4.
Hover over RATE to see the current choice.
If the clock stops, *Spiral* keeps the last tempo; unplug the clock to go back to the free RATE.

A trigger at **RESET** restarts the sweep from the top, and the next clock pulse counts as the first beat. In Barber the sweep glides back to its start.
The sweep glides to its new position, so there is no jump.

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.
While bypassed, *Spiral* keeps counting the clock, so it comes back in time.
The effect plays at the same loudness as the bypassed sound.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.

##### Settings

Right-click the panel to set the **"Stereo spread"**, how far apart the left and right sweeps move:

- **0°**: both channels sweep together.
- **90°** (default): a wide, moving stereo image.
- **180°**: left and right sweep in opposite directions, the widest setting.

In Barber both channels rise (or fall) together; the spread staggers them, so the stereo image keeps turning.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.

- **Classic Four**: four stages, slow sine sweep, no resonance. The classic small phaser pedal.
- **Vocal Swirl**: four stages with strong positive resonance, a talking, singing sweep.
- **Deep Twelve**: twelve stages and a very slow sweep with resonance, the big synth phaser.
- **Hollow Sweep**: eight stages with negative resonance, a hollow, nasal sweep.
- **Vibe Chorus**: Vibe mode at a medium speed, the classic throbbing vibe.
- **Vibe Vibrato**: Vibe mode, faster, with MIX at 100% for a pure pitch vibrato.
- **Endless Rise**: Barber mode going up, eight stages with some resonance, slow: a sweep that climbs forever.
- **Falling Spiral**: Barber mode going down, twelve stages with negative resonance, a hollow sound that keeps sinking.

#### Starter tips

On electric piano or clean guitar, try Classic Four with RATE very slow.

For a "frozen" filter tone, set DEPTH to 0 and tune it with MANUAL; add FDBK for a more pronounced, vocal colour.

Patch an envelope into ENV with DEPTH low for a phaser that opens up when you play harder.

S&H with high FDBK and a medium RATE gives a stepped, robotic effect.

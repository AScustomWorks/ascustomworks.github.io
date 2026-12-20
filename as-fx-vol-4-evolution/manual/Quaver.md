*Quaver* is a true pitch vibrato in the style of analog vibrato pedals.
Unlike a chorus, you hear only the wobbling signal, so the pitch itself bends.
It can fade in slowly after each note, like a singer or a violinist.

- **SPEED**: vibrato speed, from 0.1 Hz to 15 Hz. The LED above the knob follows it. With a clock patched, SPEED picks a division of the clock instead.
- **DEPTH**: how far the pitch bends, up to half a semitone up and down. At very slow speeds the vibrato gets gentler on its own, like a vintage unit.
- **RISE**: how long the vibrato takes to fade in, from instant to 3 seconds.
- **SHAPE**: triangle (left) for a straight, mechanical wobble or sine (right) for a smooth, natural one.

The LED also shows the fade-in: it gets brighter as the vibrato rises.

##### Inputs and outputs

The SPEED CV input follows 1V/octave: +1V doubles the speed.
With a clock patched, it moves one division per volt.

The DEPTH and RISE CV inputs add to their knobs.
0V to 10V covers the whole range.

While the **GATE** input is HIGH, the vibrato rises over the RISE time.
When the gate goes LOW, it fades out quickly.
Patch the gate from your keyboard or sequencer and every new note starts straight and then bends, as a singer does.
With nothing patched, the vibrato rises when you turn off the bypass.

The **L** and **R** inputs take your signal.
With only L connected (marked **MONO**), the same signal goes to both outputs.
The **L** and **R** outputs on the right are the stereo output.

##### Clock and Reset

Patch a clock into **CLOCK** and the vibrato follows its tempo.
SPEED now picks how many wobbles happen per clock pulse:

- 1 every 2 pulses, 1 per pulse, 3 every 2, 2 per pulse
- 3 per pulse, 4 per pulse, 6 per pulse, 8 per pulse

Hover over SPEED to see the current choice.
If the clock stops, *Quaver* keeps the last tempo; unplug the clock to go back to the free SPEED.

A trigger at **RESET** restarts the wobble from the top, and the next clock pulse counts as the first beat.
The old and the new wobble blend smoothly, so the pitch never jumps.

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.

##### Settings

Right-click the panel to set the **"Stereo"** mode:

- **Linked** (default): both channels bend together, a pure vibrato.
- **Wide**: the right channel moves slightly behind the left, which adds a stereo swirl.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.

- **Classic Vibrato**: medium speed and depth, the go-to sound.
- **Delayed Vibrato**: the vibrato fades in over 1.2 seconds. Use it with a gate.
- **Slow Warble**: slow triangle wobble, like a worn tape.
- **Wide Shimmer**: fast and shallow, with the Wide stereo mode.

#### Starter tips

On a lead synth, use Delayed Vibrato with the keyboard gate for expressive long notes.

Patch an LFO or an envelope into the DEPTH CV input to make the vibrato grow during a phrase.

*Mosaic* is a four-lane CV and gate sequencer.
Its size and tools are made to move the knobs of your effects in time with the music: a filter that talks, a tremolo that changes rhythm, a delay that jumps between divisions.
It also plays melodies and bass lines: the Notes display shows note names, and with 8 scenes of 16 steps you get up to 128 different steps, and up to 256 steps in a row with the 16 blocks of the chain.
You draw the steps on the screen, store up to 8 scenes and play them one after another with a programmable chain.

*Mosaic* follows an external clock; it has no clock of its own.

##### Lanes

There are four lanes, **A** to **D**.
Each one has 16 steps, and each step has:

- a value, that sets the voltage at the lane's **CV** output,
- a gate, that sends a pulse at the lane's **GATE** output,
- a probability, the chance that the gate fires on that step.

Each lane has its own length, from 1 to 16 steps, so lanes of different lengths can run against each other.

Press **A**, **B**, **C** or **D** to show that lane on the screen.
The pad of the lane on the screen stays lit; the others flash when their gates fire.

##### The screen

The top line shows the **SCENE** that's playing, the **LANE** on the screen and the **STEP** that's playing, followed by the number of steps that play in this scene.

- **VALUES** tab: drag across the bars to draw the values. Click the squares under the bars to turn gates on or off; drag across them to set several at once.
- **PROB** tab: the same bars show the probability of each step, from 0% at the bottom to 100% at the top.
- Hover over a bar to see its value: the voltage in **VALUES**, the probability in **PROB**.
- Right-click a bar to type its value, as on a knob: a voltage in **VALUES** (for example 2.5), a percentage in **PROB**. Press Enter to apply.
- With **View > Knob scroll** turned on in Rack, scroll the mouse wheel over a bar to move it in small steps: one **Snap** step (1% of the range with **Snap** off), or 5% of probability. With it off (Rack's default), the wheel scrolls the rack as usual and never changes the pattern.
- Drag the red handle above the bars to set the length of the lane.
- Small marks above steps 1, 5, 9 and 13 show the beats.
- Steps after the lane length, or after the end of the scene, are drawn dimmed: they don't play.
- **SHIFT** arrows: move every step of the lane one place to the left or to the right, with all it holds (value, gate, gate length and probability). The step that falls off one end comes back at the other, inside the lane length. They work in the **VALUES** and **PROB** tabs.
- **CHAIN** tab: the chain (see below).

The step that's playing is drawn brighter, with a red gate.
What you draw is saved in the scene that's playing.
With **CHAIN** on, that scene changes as the chain moves on, so your edits can land in another scene: edit with **CHAIN** off, or press **PAUSE** first, unless you are looking for surprises.

##### Clock and reset

Each pulse at **CLOCK** moves every lane one step.

A pulse at **RESET** sends every lane back to step 1, and the chain back to its first block.
The next clock plays step 1, so the sequence stays on the beat.
A reset that arrives together with a clock pulse plays step 1 on that same pulse.

The **RESET** pad works differently: step 1 starts the moment you press it, and the next clock plays step 2.
Use it to restart the sequence by hand on the beat.
If step 1 has a gate, it sounds while you hold the pad.
With the clock stopped, the pad only shows step 1, and the first clock plays it.

##### Gates and probability

By default a gate is as long as the clock pulse (**"Gate length"** set to **Clock pulse**).
Many clocks send very short pulses, so the **GATE** outputs work as triggers: they are made for inputs that react to a pulse, like a mode or voicing trigger, a bypass input or a reverb crash.

For gates held high, like the gate input of an envelope, set **"Gate length"** to a share of the step: from **10%** to **90%** of the time between clocks, whatever the clock's pulse width.
*Mosaic* measures that time from the last two clocks and saves it with the patch, so the first step after opening a patch already has the right length. When the clock stops, *Mosaic* keeps the last time it measured: if you start it again (or open the patch) at a very different tempo, the first step is sized for the old one. With swing or a changing tempo, the length follows the last step; if the next clock comes before a gate ends, the gate drops briefly so the new step retriggers.

At **100% (tie)** the gate stays high until the next clock and the next step with a gate continues it without retriggering, so the two steps become one long note: patched to a synth voice with **"Glide"** on, they play legato. A step without a gate still ends the note.

A single step can have its own gate length: right-click its gate square and pick one, or **Lane** to follow the lane again. Steps with their own length show a small triangle in the corner of the square; hover over a square to read its length.

On each step with a gate, *Mosaic* rolls the dice with that step's probability: if it fails, the gate doesn't fire.
The probability of a step without a gate has no effect.

##### Scenes

A scene stores the four lanes: values, gates, probabilities and lengths.
The lane settings of the menu (range, snap, glide, gate length, direction) are the same for every scene.
Each step stores a position inside the output range, not a voltage: if you change the range later, the voltages change with it (2V in 0V to 10V becomes 0.6V in 0V to 3V).

Turn **SCENE** to pick one of the 8 scenes, or press **NEXT** (or send a trigger to the **NEXT** input) to go to the next one.
The **SCENE** input adds to the knob: 0V to 10V covers the 8 scenes.

The new scene starts when the scene that's playing ends.
A scene ends after as many clocks as its longest patched lane, meaning lanes with a cable at their **CV** or **GATE** output.
With nothing patched, all four lanes count.
At that point every lane goes back to its first step, so lanes of different lengths line up again, and **END** sends a trigger.

Right-click the panel and set **"Scene change"** to **"Immediate"** to change scenes on the next clock instead.

While the clock is stopped, the knob shows its scene right away, so you can edit any scene.

##### Chain

The chain is a list of up to 16 blocks, each one with a scene number.
Press **CHAIN** (green light) to play the chain instead of the scene of the knob: when a scene ends, the next block starts, and after the last block it goes back to the first one.
The same scene can be in several blocks, so a song form like 1-1-2-1-3 doesn't need copies of the scenes.

In the **CHAIN** tab of the screen:

- Drag a block up or down, or use the scroll wheel over it (with **View > Knob scroll** on), to change its scene.
- Drag a block sideways to move it to another position.
- Click **+** to add a block; it gets the lowest scene that isn't in the chain yet.
- Right-click a block to remove it.

The block that's playing has a red border.

With **CHAIN** on, the **SCENE** knob does nothing.
Turning the chain on starts it at its first block when the scene that's playing ends.
Turning it off keeps the scene that's playing, and the knob moves to it.
Hold **Shift** and click **CHAIN** to turn it off and go to the scene of the first block instead.

With **CHAIN** on, **NEXT** jumps to the next block on the next clock.

##### Pause

Press **PAUSE** to arrange your scenes and the chain while the rest of the patch keeps playing.
A trigger at the **PAUSE** input does the same as pressing the pad: one trigger pauses, the next one resumes. Patch it from another sequencer to stop the sequence on cue and leave a freeze or a reverb tail ringing on its own.
With a gate, only its start counts: *Mosaic* stays paused after the gate ends, until the next one.
A trigger that arrives together with the clock acts on that same beat: when it pauses, the sequence stays on the step before; when it resumes, the sequence starts right there.
While paused, *Mosaic* ignores the clock, the **CV** outputs hold their voltage and no gates fire.
Turn **SCENE** to show any scene on the screen and edit it, also with **CHAIN** on.

Turn **PAUSE** off and the next clock plays step 1 (the first block, with **CHAIN** on).
Turn it off just before the beat or right on it, or press **RESET** to line it up.
To pick up where it stopped instead, right-click the panel and set **"Resume after pause"** to **"Continue"**: the next clock plays the step after the one where you paused.
Pressing **RESET**, turning **SCENE** or switching **CHAIN** while paused still starts again from step 1.

##### END output

**END** sends a trigger on the clock where a new scene starts.
Patch it to the **NEXT** input of *Ouroboros* and each scene of *Mosaic* also changes the effects loops.

##### Settings

Right-click the panel to change the settings of one lane (**"Lane A settings"** to **"Lane D settings"**) or of all four (**"All lanes settings"**):

- **"Output range"**: the voltage of the **CV** output, from **0V to 10V** (the default, the CV range of AS effects) down to **-1V to 1V**.
- **"Display"**: **Volts** (default) or **Notes** (see below).
- **"Snap"**: splits the range in equal steps (8 to 36), so the values jump instead of moving smoothly. It has no effect in **Notes** mode.
- **"Sample & hold"**: when on, the **CV** output changes only on steps whose gate fires, so the probability affects the CV too. When off, the CV follows every step.
- **"Glide"**: a smooth slide from one step to the next, from 10 milliseconds to 1 second.
- **"Glide on"**: **Every step** (default), or **Tied steps only**: the CV jumps from step to step and slides only into the step after a tie (**100% (tie)**), like the slide of the classic acid bass sequencers. Set a **"Glide"** time too: **25 ms** is close to the classic sound (it reaches the new note in about 60 milliseconds); 50 ms is a lazier slide.
- **"Gate length"**: how long the **GATE** output stays high: **Clock pulse** (default) or **10%** to **100% (tie)** of the step (see "Gates and probability").
- **"Direction"**: **Forward**, **Backward**, **Ping-pong** or **Random**.
- **"Reset to defaults"**: the settings above back to their defaults (0V to 10V, Volts, Snap off, Sample & hold off, Glide off, Glide on Every step, Gate length Clock pulse, Direction Forward). The steps don't change.

Below them, the menu edits the scene and the lane on the screen.

Under the scene number:

- **"Scene change"**: when a new scene starts (see "Scenes"). It applies to every scene.
- **"Resume after pause"**: **Restart at step 1** (default) or **Continue** from the step after the paused one (see "Pause"). It applies to every scene.
- **"Edit scene"**: **"Copy"**, **"Paste"**, **"Copy to"**, **"Clear"**.

Under the lane letter:

- **"Edit lane"**:
  - **"Copy"** and **"Paste"**: the whole lane, also between *Mosaic* modules.
  - **"Clear"**: everything in the lane back to the default: values at 0, gates off, gate lengths from the lane, probabilities at 100% and a length of 16 steps.
  - **"Randomize values"** and **"Reset values"** (all to 0).
  - **"Randomize gates"** (each gate on or off at random, about half of them on) and **"Reset gates"** (all off).
  - **"Randomize gate lengths"** (each step its own random length, from 10% to 100% (tie)) and **"Reset gate lengths"** (every step follows the lane's **"Gate length"** again).
  - **"Randomize probabilities"** (about half the steps stay at 100%, the others get 20% to 90%) and **"Reset probabilities"** (all to 100%).
  - **"Reverse"**: plays the lane backwards for good: the steps inside the lane length swap places, with their values, gates, gate lengths and probabilities.
  - **"Shift left"** and **"Shift right"**: the same as the **SHIFT** arrows on the screen.
  - Each randomize and reset changes only its own part of the steps, on all 16 steps.
- **"Load lane pattern"**: ready-made shapes, rhythms, swells and arpeggios for the lane. They set the values and the length; gates and probabilities stay as they are. Shapes, rhythms and swells switch the lane to **Volts** and fit its range; arpeggios switch it to **Notes**. **"User"** lists your own patterns (see below).
- **"Save lane as pattern..."**: saves the lane as your own pattern, to start new patches from it.

Copy and paste work between *Mosaic* modules too.

##### Your own patterns

**"Save lane as pattern..."** saves the values, gates, gate lengths, probabilities and length of the lane on the screen to a file in the patterns folder.
**"Load lane pattern"** > **"User"** loads one into the lane on the screen, replacing all of them.
To rename or delete patterns, use **"Load lane pattern"** > **"Open patterns folder"**.

What a pattern keeps depends on the lane's **"Display"** setting when you save it:

- **Volts**: the shape. Loaded into a lane with another range, it stretches or shrinks to fit, like the ready-made patterns, and the lane switches to **Volts**.
- **Notes**: the notes. Loaded into any lane, they play the same notes and the lane switches to **Notes**. Notes outside the lane's range are clipped to its top or bottom.

##### Notes mode

Set **"Display"** to **Notes** to play melodies with a lane.
The lane plays semitones at 1V/octave, and the screen shows note names instead of voltages, with 0V = C4.
The top line of the screen shows the mode of the lane on the screen: **VOLTS** or **NOTES**.

- Drawn steps jump to the nearest semitone; **Glide** still slides between notes.
- Right-click a bar to type a note (C#4, Db4, c4) or a voltage.
- The mouse wheel over a bar (with **View > Knob scroll** on) moves one semitone; with **Shift**, one octave.
- With a range of up to 6V, faint lines mark each C.
- The range sets how easy it is to draw notes: **0V to 1V** is one octave, easy to draw; **0V to 3V** is three octaves; with **0V to 10V** the notes are too close to draw, so type them or use the wheel.
- **"Randomize values"** picks random semitones. To keep them in a scale, patch the lane through a quantizer.

With the **PDL** input of *Howl* on **1V/oct**, C4 is the root note set with Howl's PEDAL knob: G4 plays a fifth above it.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.

The presets use the same lanes for the same jobs: **A** = filter, **B** = flanger or modulation, **C** = tremolo, **D** = extra.

- **Effect Starter**: a different pattern on each lane, to hear something right away.
- **Tremolo Rhythms**: four tremolo rhythms on lane C, in a chain.
- **Filter Talk**: arpeggio shapes with a short glide for a filter cutoff: the filter sings the progression.
- **Tape Warp**: sample & hold with slow glides, for delay time or depth.
- **Build and Drop**: build-up, stutter, half time and drop, in a chain.
- **Song Form**: verse, chorus and bridge in the chain 1-1-2-1-3.
- **Polyrhythm**: lanes of 3, 4, 5 and 7 steps. Patch all four lanes to hear them drift apart and meet again.
- **Random Drift**: probabilities from 40% to 70% with sample & hold, movement that never repeats the same way.
- **Direction Play**: the same ramp forward, backward, ping-pong and random.
- **Synth Arps (0-3 V)**: arpeggios in tune at 1V/octave for an oscillator, with a walking bass on lane B.

Three presets play acid bass lines on a synth voice instead: **A** = pitch (1V/octave, in **Notes** mode) and its **GATE** to the envelope, **B** = accent (the **CV** to the VCA or envelope amount, the **GATE** to an accent input), **C** = filter cutoff, **D** = resonance.

- **Acid Slide Bass**: a line with ties that slide (**"Glide on"**: **Tied steps only**), accents on B, and a second scene with the line a fourth higher, other slides and other accents, in the chain 1-1-1-2.
- **Acid Wander**: the same kind of line with probabilities, short and long gates per step, and a filter moving in ping-pong over 10 steps: it never plays twice the same way.
- **Acid Octaves**: a 16-step line in A minor that jumps between octaves, with rests, slides and accents, and a long slide down at the end of the bar. Lane A is on **-3V to 3V** so the low notes fit.

These presets are made for specific effects; patch the lanes as listed:

- **Sequenced Wah**: A to the Pedal CV of *Howl*, B to the Fuzz CV of *Monolith*, the **GATE** of C to Howl's Voicing input.
- **Rhythmic Delay**: A to the Time CV of *Facsimile* with its clock patched, B to Reverse, C to Hold, D to Feedback CV.
- **Dub Throws**: dub-style reverb throws with *Rainfall*: only some snare hits go into the reverb and their tails ring on, with a driven throw and a spring crash (half the time) at the end of the chain 1-1-1-2. A to Dwell CV (Dwell works as the send: at 0 nothing goes in, so the tails keep ringing) and its **GATE** to Crash, B to High cut CV, C to Mix CV; set Rainfall's Dwell and Mix knobs to 0, High cut fully open, Type Spring. The throws fall on beats 2 and 4 with the clock at 8th notes.
- **Stepped Phaser**: A to the Manual CV of *Spiral*, B to the Envelope input of *Vertigo*, C to Spiral's Feedback CV.
- **Rotary Footswitch**: A to the Mode CV of *Doppler*, B to its Drive CV, the **GATE** of C to the Voices CV of *Junia*.
- **Tremolo Shapes**: A to the Rate CV of *Tremors* with its clock patched, the **GATE** of B to Shape CV, C to Depth CV, D to Skew CV.
- **Pedalboard Scenes**: A to a filter cutoff, B to flanger depth, C to tremolo depth, the **GATE** of D to the Bypass CV of an effect, and **END** to the NEXT input of *Ouroboros*.
- **Vibrato Swells**: A to the Gate input of [*Quaver*](Quaver.md#manual), B to the Drive CV of *Kaiju*, C to Quaver's Depth CV.

How much each lane moves an effect depends on the effect's knob and CV amount: start with the knob halfway.

#### Starter tips

- Patch lane A to the cutoff of a filter: it's the easiest way to hear what *Mosaic* does.
- A short glide (10 milliseconds) smooths the jumps between steps without losing the rhythm.
- Give each lane a different length (16, 12, 6) for patterns that take a long time to repeat.

#### Expert tips

- With the effect's clock patched, a Rate or Time CV of 1V moves one division. Set the lane to **0V to 3V** with **36 steps** of snap and draw at the 0V, 1V, 2V and 3V lines to jump between divisions.
- The arpeggios of **"Load lane pattern"** load as notes at 1V/octave, from C4 (0V) up to three octaves (3V), and switch the lane to **Notes**: patch them to an oscillator, or to the **PDL** input of *Howl* with its **"Pedal CV"** set to **1V/oct**, and the filter plays the notes. Use a range that reaches 3V (**0V to 3V** or wider); with a smaller one the highest notes are clipped.
- Screen edits can't be undone with Ctrl+Z: copy the lane or the scene before a big change.

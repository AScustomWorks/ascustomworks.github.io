*Fracture* is a stereo glitchbox for live playing: it repeats, chops and stops whatever you send it.
It has three functions, each with its own pad and gate input: **STUTTER** repeats a short fragment, **SLICE** cuts the last bar into slices and plays them in a new order, and **TAPE** brakes the sound to a stop like a tape machine and spins it back up.

*Fracture* records your signal all the time, so every function works on what you just played.
Nothing happens until you press a pad: with no function on, your signal passes through untouched.

##### Pads and gates

- **STUTTER**, **SLICE** and **TAPE**: press a pad to switch its function on. Each pad lights while its function is heard.
- **PADS**: **H** (Hold) keeps a function on while you hold its pad; **L** (Latch) switches it on with one press and off with the next.
- The gate inputs **STUTTER**, **SLICE** and **TAPE** switch the same functions on while the gate is HIGH, in both modes, so you can play them from a sequencer.

STUTTER and SLICE take turns: if both are on, you hear the last one you switched on, and the other one's pad lights dimly.
Switch the last one off and you go back to the other.

TAPE comes after them: it brakes whatever you are hearing, your signal, the stutter or the slices.
While the tape is stopped, switching STUTTER or SLICE on is silent until you release TAPE.

##### Stutter

STUTTER records a fragment as you play it and then repeats it.
The first pass is your live signal, so the stutter starts right when you press the pad.

- **LENGTH**: the length of the fragment, from 10 milliseconds to 1 second. With a clock it follows the clock instead (see "Clock").
- **DECAY**: each repeat gets quieter. At 0 the repeats keep their level; at 100% each repeat is 7.5 dB quieter.
- **PITCH**: each repeat rises or falls in pitch, up to 12 semitones per repeat. The total change stops at 24 semitones up or down. The pitch changes like tape: higher repeats are also shorter.
- **REVERSE**: **OFF** plays the repeats forward, **ON** backwards, and **ALT** alternates forward and backward.

Turning LENGTH down while the stutter plays shortens the next repeats.

##### Slice

SLICE takes the last bar you played, cuts it into slices and plays them in another order while it is on.
It works on audio you already heard, so it starts at once.
If you just changed what you are playing, wait one bar before pressing SLICE, or part of the old material will still be in the slices.

- With a clock, the bar is the last 4 clock pulses, and the slices follow the clock. With no clock, the stretch is **SLICES** times **LENGTH** (16 times LENGTH with a pattern), up to 8 seconds.
- **PATTERN**: at the first position (Chaos), **CHAOS** chooses the slices. From 1 to 16 it plays one of 16 fixed patterns of 16 steps. The tooltip shows the name of each pattern.
- **CHAOS**: at the Chaos position of PATTERN, 0 plays the slices in order, and turning it up plays more slices out of place, repeated or backwards. With a pattern, it is the chance that each step leaves the pattern.
- **SLICES**: cuts the bar into **4**, **8** or **16** slices. It only applies at the Chaos position of PATTERN: the patterns always use 16 steps (see "Settings").

The patterns:

- **1 Forward**: the bar in order.
- **2 Gate 8ths**: every other step is silent.
- **3 Offbeat**: only the offbeats play.
- **4 SL gate**: a syncopated on/off rhythm.
- **5 Reverse**: the whole bar backwards.
- **6 Ping-pong**: the first half forward, then the same half backwards.
- **7 Stutter 1**: the first step of each half repeats four times.
- **8 Roll**: the bar ends with a four-step roll.
- **9 Tresillo**: a 3-3-2 rhythm.
- **10 Swap**: the first two beats change places, and so do the last two.
- **11 Half-repeat**: each half of the bar repeats its first beat.
- **12 Kick loop**: the first two steps of every beat play twice.
- **13 Reverse 4th**: every fourth step plays backwards.
- **14 Gate reverse**: like Gate 8ths, with every other note backwards.
- **15 Skip 3**: jumps three steps at a time, for a broken, shifting feel.
- **16 Broken**: repeats, silences and reversed steps.

##### Tape stop

TAPE slows the sound down to a stop, with the pitch falling as it slows, like pressing stop on a tape machine.
When you release it, the tape spins back up and joins your live signal again.

- **STOP**: how long the tape takes to stop, from 50 milliseconds to 8 seconds. With a clock it follows the clock instead (see "Clock").
- **SPIN-UP**: how long the tape takes to get back to speed when you release it, from 0 to 2 seconds. At 0 it comes back at once.

A stopped tape is silent.
Releasing TAPE in the middle of a stop spins it back up from that speed.

##### Mix

- **MIX**: the balance between your dry signal and the effect while a function is on. The default is 100%, only the effect, like a stutter pedal. Lower it to keep your dry signal under the effect.

When no function is on, you always hear your dry signal, whatever the MIX setting.

##### Clock

Connect a clock to **CLK** to lock *Fracture* to your tempo.
The **SYNC** light blinks once per LENGTH while a clock is running, and stays off without one.

With a clock, the knobs pick divisions of the clock pulse instead of times.
With a clock of one pulse per quarter note:

- **LENGTH**: 1/16, 1/8, 1/6, 1/4, 1/3, 1/2 and 2/3 of a pulse, 1, 2 and 4 pulses (from a 1/64 note to one bar). The 1/6, 1/3 and 2/3 steps are triplets.
- **STOP**: 1/4, 1/2, 1, 2, 4 and 8 pulses, up to 8 seconds at slow tempos.

With a clock, STUTTER waits for the next LENGTH division before it starts, so the repeats land on the beat.
You can turn this off in the menu (see "Settings").

The **RESET** pad and the **RESET** input do the same thing: they realign the clock count and restart the slice pattern from its first step.
The RESET pad flashes on every reset, from the pad or the input.

##### Export WAV

Press **EXPORT WAV** to save what you are hearing as a WAV file.
*Fracture* records it as it plays and then asks where to save it.

- With a clock, it waits for the next bar and records exactly one bar, so the file loops in time.
- Right-click the panel for **"Export length"** to record **1**, **2** or **4** bars (with no clock: that many passes of the slice pattern or stutter repeats).
- With no clock, it records one pass of the slice pattern, or one stutter repeat, starting at the next one. With only TAPE on, it records from the press for the STOP time plus half a second.
- It records the effect only, without your dry signal, whatever the MIX setting.
- The longest recording is 16 seconds.

The screen shows the progress in red at the top right.
Press EXPORT WAV again while it waits or records to cancel.
If no function is on, it shows "Nothing to export"; if the function stops while it waits, "Export cancelled".
Load the file into [*Ensō*](Enso.md#manual) with **"Load WAV..."** to keep playing it.

##### Display

The screen shows what you are hearing:

- **INPUT**: your signal over the last 2 seconds, the clock tempo (or NO CLOCK) and the LENGTH setting.
- **STUTTER**: the recorded fragment, with a line where it is playing, the repeat number, the pitch change and REV when it plays backwards. The bar at the bottom shows the level of the repeats as DECAY lowers it.
- **SLICE**: the bar with its slices, the one playing highlighted, and the pattern name or the CHAOS amount. The row at the bottom shows the steps: the one playing is yellow, or light blue when CHAOS changed it, and the silent steps of the pattern are empty.
- **TAPE**: the recorded sound with a line where the tape is reading, the tape speed, and a speed bar at the bottom.

##### Inputs and outputs

LENGTH, MIX and CHAOS have CV inputs.
Each voltage adds to its knob.

- LENGTH with no clock, MIX and CHAOS: 10V covers the whole range.
- LENGTH with a clock: each volt moves one division.

The **L** and **R** inputs (marked **I**) take your signal.
With only L connected, both channels get your mono signal.

The **L** and **R** outputs (marked **O**) are the stereo output.
Signals above about 8V are softly limited, so very hot inputs come out rounded instead of clipping hard.

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.

##### Settings

Right-click the panel for these options:

- **"Sync start (with a clock)"**: with a clock, STUTTER waits for the next LENGTH division before it starts. On by default; turn it off to start the stutter right when you press.
- **"Export length"**: 1 (default), 2 or 4 bars for EXPORT WAV (see "Export WAV").
- **"SLICES switch"**: **"Chaos only"** (default) makes the patterns always use 16 steps. **"Chaos and patterns"** applies SLICES to the patterns too: with 4 or 8 slices each pattern is shortened to that many steps, and most silent steps disappear.

##### Notes

Changing Rack's sample rate switches every function off and starts recording from scratch, because what was recorded at the old rate no longer fits.
The same happens when you load a patch: SLICE and STUTTER only have audio from the moment *Fracture* starts running.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.

- **Classic Stutter**: short 1/16 note repeats, no pitch change.
- **Rising Stutter**: 1/8 note repeats that climb in pitch and fade a little.
- **Falling Stutter**: 1/8 note repeats that drop in pitch and fade out.
- **Reverse Flip**: quarter note repeats, alternating forward and backward.
- **Turntable Stop**: a quick stop and a fast spin-up, like stopping a record by hand.
- **Tape Death**: the longest stop, 8 seconds, and a slow spin-up.
- **SL Gate**: the SL gate pattern, a rhythmic on/off chop.
- **Breakbeat Chop**: the Skip 3 pattern with a little CHAOS, for broken beats.
- **Reverse Bar**: the whole bar backwards.
- **Glitch Storm**: high CHAOS on 16 slices, and fast stutters that rise and flip direction.

#### Starter tips

Start with a drum loop and a clock, press SLICE and turn PATTERN to hear each pattern.

Set PADS to L and press STUTTER and SLICE one after the other to switch between them.

Hold TAPE at the end of a phrase for a tape stop, and let go on the downbeat to bring the groove back.

Send gates from a sequencer to the STUTTER, SLICE and TAPE inputs to play *Fracture* in time with your patch.

Chain [*Ensō*](Enso.md#manual) before *Fracture*, both on the same clock, to slice and stutter a WAV file.

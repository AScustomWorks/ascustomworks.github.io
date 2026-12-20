*Ensō* is a stereo looper that you play like a looper pedal.
Record a phrase, let it repeat, and stack more layers on top of it, alone or locked to the tempo of your patch.
The loop is saved with your patch, and you can play everything from a MIDI footswitch.

##### Inputs and outputs

- **IN L** and **IN R**: the signal to record. With only **IN L** connected, both channels record it.
- **OUT L** and **OUT R**: the loop, mixed with your live signal (see **"Dry thru"** below).
- **EOC**: a short trigger each time the loop starts over.
- **CLK OUT**: a clock that follows the loop (see "Clock out" below).

##### The REC/PLAY pad

One pad does almost everything, like the single switch of a looper pedal:

- Press it with nothing recorded to start recording.
- Press again to close the loop: it starts playing at once.
- While it plays, press to *overdub* (record a new layer on top), and press again to go back to playing.
- When stopped, press to play from the start.
- Double-press to stop.
Double-pressing right after starting a recording cancels it, and double-pressing while playing also drops the bit of overdub the first press started.
- Hold it for 1 second to clear the loop.

The pad lights red while recording, green while playing and yellow while overdubbing.
It blinks while it waits for the clock (see "Playing with a clock").

##### The other pads

- **STOP**: stops the loop. Press **REC/PLAY** to play it again from the start.
- **CLEAR**: erases the loop.
- **UNDO/REDO**: takes away the last overdub, and pressing it again puts it back. "The last overdub" is everything you recorded between entering and leaving overdub, even if it lasted several laps. The left LED lights when there is something to undo, the right one when there is something to redo.
- **REV**: plays the loop backwards. Press again to go back to normal.
- **HALF**: plays the loop at half speed, one octave down. Press again to go back to normal.
- **BYPASS**: your signal goes straight to the outputs. The looper keeps running underneath: it keeps recording, playing and following the clock, so you can bring it back in at any time.

Every pad has a trigger input under it.
The **REC/PLAY** input works exactly like the pad: two triggers close together stop the loop, and a gate held for 1 second clears it.
A trigger on **REV** or **HALF** switches it on or off.

You can overdub while the loop plays backwards or at half speed.
When you switch back to normal, the new layer sounds backwards or twice as fast, which is part of the fun.

##### Knobs

- **LEVEL**: the volume of the loop, from silent to +6 dB, with 0 dB at the center.
- **FADE**: how much of the loop stays each time an overdub goes around. At 100% (the default) every layer stays. Lower it and older layers fade away little by little while you keep overdubbing, so the loop slowly changes. FADE only acts while overdubbing: just playing never wears the loop out.

Layer after layer, the loop can get much louder than your input.
If it gets too hot, turn **LEVEL** down, or keep **FADE** a little below 100%.

##### The screen

The screen shows the waveform of the loop with a line for each beat and a stronger line for each bar.
The moving line is the playhead.
Below it you see what *Ensō* would undo or redo (**UNDO**, **REDO**), **REV** and **1/2** when they are on, the length in beats with the tempo, and the state: **EMPTY**, **REC**, **PLAY**, **DUB** or **STOP**.

##### Playing without a clock

With nothing connected to **CLOCK**, everything happens the moment you press.
The loop lasts exactly the time between your two presses.

*Ensō* guesses how many beats the loop has, picking the tempo closest to 120 BPM, and shows it on the screen.
If the guess is half or double the real tempo, right-click the panel and use **"Loop beats x2"** or **"Loop beats ÷2"**.

##### Playing with a clock

Connect a clock to **CLOCK** (one pulse per beat) and *Ensō* locks to it: the loop always lasts whole beats or whole bars, and every lap starts right on the beat.

Right-click the panel and choose how *Ensō* finds the start and the end in **"Quantize (with clock)"**:

- **"Bar from rec start"** (the default): recording starts on the beat you press, and that beat becomes bar 1 of the loop. The loop closes at the end of the bar you are in when you press again, so it always lasts whole bars counted from your start. This is the one for playing live against a sequence or a drum machine.
- **"Bar"**: recording starts and closes on the bars of the clock, counted from its first pulse or from the last trigger on **RESET**. Use it when a sequencer sends its reset to **RESET**, so that *Ensō* knows where the "1" of your song is.
- **"Beat"**: recording starts and closes on any beat, so the loop can last any number of beats.

Set **"Beats per bar"** in the same menu (3 to 7, 4 by default).
*Ensō* can't tell your time signature from the clock, since 12 beats can be 3 bars of 4 or 4 bars of 3.

The length of the loop comes from where you close it: close it in bar 3 and the loop is 3 bars long.

##### When to press

People press a little late, so *Ensō* forgives it: a press that arrives just after a beat (up to a quarter of a beat, at most 150 milliseconds) counts as if it had landed right on that beat.
To start recording, nothing is lost: *Ensō* keeps the last moments of your input, so your first note is in the loop.

With **"Bar from rec start"**:

- **To start**: press on the "1", either right on it, a little before, or a little after. Don't press at the start of the beat before: *Ensō* would take it as a late press of that beat and start there.
- **To close**: press anywhere in the last bar, but not right at its start. Pressing just after the "1" of the last bar counts as a late press of the bar before, and the loop comes out one bar shorter.
- **To play after a stop**: press on the loop's "1".

While *Ensō* waits for the right beat, the **REC/PLAY** light blinks.
Overdub, **STOP**, **REV** and **HALF** wait for the next beat.

If the clock stops, the loop keeps playing at the last tempo, and lines up again when the clock comes back.

##### Restart

The small red button next to **RESET** sends a playing loop back to its start.
Without a clock it jumps there at once.
With a clock the next beat becomes the start of the loop and its new bar 1; the light above the button blinks until then.

A trigger on **RESET** does the same, but with a clock it also tells *Ensō* where the "1" of the clock is (for **"Bar"** mode).

##### Clock out

Without a clock connected, the loop becomes the clock: **CLK OUT** sends one pulse per beat of the loop, following the beats shown on the screen.
Use it to lock a drum machine or a sequencer to a loop you played freely.
With a clock connected, **CLK OUT** repeats it.

**EOC** and **CLK OUT** follow the loop exactly, also when it plays backwards or at half speed.

##### MIDI control

*Ensō* has its own MIDI input, so you can play it from a footswitch or a pad controller without other modules or cables.

Right-click the panel and open **"MIDI"**:

1. Pick the driver, the device and the channel (**"Omni"** listens to all channels).
2. Open a function (Rec / Play, Stop, Clear, Undo / Redo, Reverse, Half speed, Bypass or Restart), choose **"Learn"** and press the pedal or pad you want. The menu then shows its note or CC. **"Clear"** removes it.

A note or CC can drive only one function: learning it for a new function takes it away from the old one.
The press you use to learn doesn't do anything else.

A MIDI note or CC works exactly like the pad, so double-pressing and holding work the same way.
One switch assigned to **Rec / Play** is enough to record, overdub, stop and clear, like a single-switch looper pedal.

For a CC, choose the kind of pedal in **"CC pedal"**:

- **"Momentary"** (default): for a switch that sends a high value while pressed and a low value when released.
- **"Latching"**: for a pedal that sends a high value on one press and a low value on the next. Each press is a tap, so holding to clear isn't available.

The menu also checks whether another module listens to the same note or CC on the same device and channel: *Ensō*, *Ouroboros* and VCV's **MIDI-Map**, **MIDI-CC** and **MIDI-Gate**.
The function then shows **"!"** next to its note or CC, and its submenu lists the other modules under **"Also used by"**.
Right after a Learn, the screen also shows **"CC 20 ALSO IN USE"** for a moment.
The note or CC is assigned anyway, in case you want one pedal to do both things.
Modules from other brands can't be checked.

The MIDI setup is saved with your patch and with your own presets.
**"Initialize"** keeps it.
Two *Ensō* modules listening to the same device and notes respond together, which also happens when you duplicate one.

##### Saving and loading

The loop is saved with your patch, together with its length and beats.
When you open the patch the loop is there, stopped; press **REC/PLAY** to play it.
The loop is written only when you save the patch: if Rack closes unexpectedly, what you recorded after the last save is lost.
If you save while recording or overdubbing, the saved loop may be cut at that point.

Press **EXPORT WAV**, or right-click the panel for **"Export WAV..."**, to save the loop as a WAV file; with no loop the screen shows "Nothing to export".
Right-click the panel for **"Load WAV..."** to bring a WAV file in as the loop.
A file longer than the maximum time is cut.
*Ensō* guesses the beats of a loaded file the same way as a loop recorded without a clock; fix the guess with **"Loop beats x2"** or **"Loop beats ÷2"** if needed.

With a clock connected, a loaded file follows the clock tempo, which can be far from the tempo it was recorded at:

- With **"Varispeed"**, the file speeds up or slows down to fit, so its pitch changes: a file at 100 BPM played with a 120 BPM clock sounds about 3 semitones higher.
- With **"Keep pitch"**, the file keeps its pitch but is lined up again at the start of every bar. If the tempos are far apart you hear a jump or a click there, because part of each bar is skipped or repeated. Keep pitch works best when the clock is within a few BPM of the file's tempo.

Presets keep the settings, not the audio.

##### Settings

Right-click the panel for:

- **"Quantize (with clock)"** and **"Beats per bar"**: see "Playing with a clock".
- **"Tempo change (with clock)"**: what happens when the clock changes tempo. **"Varispeed"** (default) speeds the loop up or slows it down with the clock, so the pitch changes too, like tape, and it never drifts. **"Keep pitch"** plays the loop at its own speed and lines it up again at the start of each bar; with big tempo changes you may hear small jumps.
- **"Max time"**: the longest loop, 30, 60 or 120 seconds (60 by default). Times shorter than the current loop can't be chosen. When a recording reaches the maximum, the loop closes by itself (with a clock, on the last whole bar that fits).
- **"Dry thru"**: on (default), your live signal goes to the outputs together with the loop. Turn it off when *Ensō* sits on an effects send and you want only the loop.
- **"MIDI"**: see "MIDI control".
- **"Loop beats x2"** and **"Loop beats ÷2"**: correct the beats guessed for a loop recorded without a clock.
- **"Export WAV..."** and **"Load WAV..."**: see "Saving and loading".

##### Notes

- *Ensō* records the first channel of a polyphonic cable.
- The loop is always kept at Rack's sample rate. If you change the sample rate, the loop is converted and keeps sounding the same.
- In a loop of *Ouroboros*, turning that loop off silences *Ensō* at once, even when *Ouroboros* is set to **Tails**: a playing loop never dies out by itself.

#### Starter tips

- Start without a clock: record a short phrase, overdub a second part, and use **UNDO/REDO** to compare the loop with and without it.
- With a drum sequence running from a clock, leave **"Bar from rec start"** on and press **REC/PLAY** on the "1" of the bar where you want to start.
- Lower **FADE** to around 70% and keep overdubbing: the loop turns into an evolving texture where the old layers slowly disappear.
- Turn on **HALF**, overdub a melody, then turn **HALF** off to hear it one octave up and twice as fast.

#### Expert tips

- Patch **EOC** to the reset of a sequencer to restart it at the top of every lap.
- Record freely with no clock, then patch **CLK OUT** to the clock input of your other modules so they follow your playing.
- Turn **"Dry thru"** off and patch *Ensō* on an effects send of a mixer: the loop comes back on its own channel, ready for its own effects, such as a reverb that only the loop goes through.

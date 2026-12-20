*Howl* is a stereo wah, auto-wah and envelope filter in one module.
One resonant filter does all three; what changes is what moves it: your hand on the **PEDAL**, a steady LFO, or how hard you play.

The three sources add together, so there is no mode switch.
You pick the effect by which knobs you turn up:

- **Wah**: LFO DEPTH and SENSE at 0. Move PEDAL by hand, or patch an expression pedal or any CV into **PDL**.
- **Auto-wah**: turn up LFO DEPTH. PEDAL sets the center of the sweep.
- **Envelope filter**: turn up SENSE. Set PEDAL low; the filter opens as you play harder.
- **Both**: turn up LFO DEPTH and SENSE together for a sweep that also reacts to your playing.

When the module loads, LFO DEPTH and SENSE are at 0, so it starts as a plain wah pedal.

##### Controls

- **PEDAL**: the filter position, from heel (low, dark) to toe (high, bright). With LFO or SENSE turned up, it is the starting point of the sweep.
- **RANGE**: moves the whole sweep up or down, up to one octave each way. Turn it left for bass or for a darker wah.
- **Q**: resonance, from a soft, wide tone to a sharp, vocal peak. Higher Q sounds more "talking", and the volume changes a little with it, as on a real wah.
- **RATE**: speed of the LFO, from 0.05 Hz to 15 Hz. With a clock patched, RATE picks a division of the clock instead.
- **LFO DEPTH**: how far the LFO moves the filter. Center is off; turn right to sweep up from PEDAL first, left to sweep down first.
- **SENSE**: how far your playing moves the filter. Center is off; turn right and harder notes open the filter (the classic envelope filter), left and they close it (a "reverse" wah).
- **RESPONSE**: how fast the filter follows your playing. Left is fast and snappy (it opens in about 1 millisecond and closes in 50 milliseconds); right is slow and smooth (30 milliseconds to open, 1 second to close).
- **MIX**: balance between the dry signal and the filtered one. 100% (default) is the full wah sound; lower values keep some of the dry sound, useful on bass.
- **VOICING**: press the button to step through the four filter types. The LED shows the current one:
    - **V** (Wah vintage): the classic guitar wah, from about 400 Hz to 2.2 kHz, with a vocal peak that gets sharper towards the toe.
    - **B** (Wah bass): a lower sweep, from about 150 Hz to 1.5 kHz, that keeps the low end of a bass.
    - **LP** (lowpass): the round, funky envelope filter sound, from about 150 Hz to 5 kHz.
    - **BP** (bandpass): a narrower, more nasal tone, from about 200 Hz to 3 kHz.

##### The sweep LED

The LED above PEDAL shows the filter at a glance.
Its brightness is the filter position: dim at the heel, bright at the toe.
Its color shows what is moving it: blue for PEDAL alone, yellow for the LFO, red for your playing (the envelope), and a mix of both when the LFO and SENSE are up together.

##### Inputs and outputs

The **I** inputs take your signal.
With only **L** connected (marked **MONO**), the same signal goes to both channels.
The **O** outputs are the stereo output.

CV inputs, each one adds to its knob:

- **PDL**: PEDAL, 0V to 10V covers the whole travel. To use an expression pedal over the full range, set the PEDAL knob to 0. With **"Pedal CV"** on **1V/oct** (see Settings), it adds octaves instead.
- **RT**: RATE, 1V/octave; with a clock patched, one division per volt.
- **L-D**: LFO DEPTH.
- **SNS**: SENSE.
- **VOI**: a trigger steps to the next voicing, like the button.

**S-C** (sidechain): patch another signal here and the envelope follows it instead of the audio input.
For example, a drum loop at S-C makes a pad or a bass "wah" in time with the drums.

**ENV** (gold) is an output: the envelope of your playing as a CV, 0V to 10V, before SENSE.
Use it to move other modules along with *Howl*.

##### Clock and Reset

Patch a clock into **CLK** and the LFO follows its tempo, staying in step with the beat.
RATE now picks how many sweeps happen per clock pulse:

- 1 sweep every 4 pulses, 1 every 3, 1 every 2, 2 every 3
- 1 per pulse, 3 every 2 pulses, 2 per pulse, 3 per pulse, 4 per pulse

With a quarter-note clock, "1 per pulse" is one sweep per beat and "2 per pulse" one per eighth note.
Hover over RATE to see the current choice.
If the clock stops, *Howl* keeps the last tempo; unplug the clock to go back to the free RATE.

A trigger at **RST** restarts the LFO, and the next clock pulse counts as the first beat.
The sweep glides to its new position, so there is no jump.

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at the jack below it does the same.
The change fades smoothly, so there are no clicks.
While bypassed, *Howl* keeps counting the clock, so it comes back in time.

With MIX at 100% and Q at its default, each voicing plays at about the same loudness as the bypassed sound on the material it is made for: V and LP on guitar, bass and drums, B on bass, BP on guitar and bass.
B sounds a little softer on guitar, and BP a little softer on drums, because their sweeps leave out part of those sounds.
A wide auto-wah on guitar sounds a few dB louder with V and BP, because the sweep reaches the toe, where the guitar is brightest; lower MIX or LFO DEPTH if it jumps out.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.

##### Settings

Right-click the panel to set:

- **"LFO shape"**: **Triangle**, **Sine** (default) or **S&H** (jumps to a random spot each cycle).
- **"Stereo"**: **Linked** (default), both channels sweep together; **Wide (R at 90°)**, the right channel sweeps a quarter cycle later, for a moving stereo image.
- **"Pedal CV"**: how **PDL** moves the filter.
  - **Sweep (0-10 V)** (default): 10V covers the whole travel of the pedal.
  - **1V/oct**: each volt moves the filter one octave up from the PEDAL position (negative voltages go down), so a sequencer can play notes on the filter. In this mode the PEDAL knob shows the frequency and the nearest note, for example "220.0 Hz (A3)": use it to set the root note. You can also type a frequency in Hz.
  - **1V/oct, Pedal quantized**: the same, with the PEDAL position rounded to the nearest semitone, so the root note stays in tune even if the knob moves a little. RANGE stays free for fine tuning: away from 0 it detunes the root on purpose (the knob then shows the cents).
  - **1V/oct, Pedal & Range quantized**: PEDAL is rounded to the nearest semitone and RANGE moves in whole semitones on its own, so the root is always an exact note and RANGE works as a transposer (up to one octave up or down).
  - In the 1V/oct modes RANGE shows semitones and cents ("+4 st +30 ct", or whole semitones like "+5 st" with Pedal & Range quantized), and you can type a value in semitones ("4.3" or "+4 st +30 ct").
  - In the quantized modes only the knob position is rounded: the notes from PDL, the LFO and SENSE move the filter on top of it as usual.

##### Notes on 1V/oct

- The root note is a position inside the voicing, so changing the voicing moves it: check the PEDAL knob again after a voicing change.
- LFO and SENSE still move the filter on top of the notes, but they flatten at the ends of the pedal travel.
- With a high Q, LP and BP make the filter "sing" the notes more clearly.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.

Classic sounds:

- **Classic Wah**: the guitar wah, ready to rock with PEDAL or an expression pedal at PDL.
- **Parked Wah**: the wah left halfway, a nasal, cutting tone.
- **Auto Funk**: a quick, steady auto-wah for funk rhythm parts.
- **Tempo Wah**: an auto-wah that follows the clock at CLK, one sweep per pulse.
- **Quack Filter**: the funky envelope filter: soft notes stay dark, hard notes quack.
- **Bass Envelope**: a deep envelope filter for bass that keeps some of the dry low end.
- **Reverse Envelope**: the filter starts open and closes when you play harder.
- **Slow Stereo Sweep**: a slow, wide bandpass sweep that moves across the stereo field.
- **Random Talker**: the filter jumps to a new spot on every LFO cycle, a stepped, robotic sound.

Classic styles:

- **Psychedelic Wah**: the vocal, rocking wah of late-60s blues rock. Rock PEDAL while you play.
- **Wakka Rhythm**: the fast "wakka-wakka" rhythm wah of 70s soul soundtracks.
- **Funky Clav**: the squelchy envelope filter of 70s funk clavinet.
- **Bubbling Envelope**: a round, bubbling envelope filter for late-70s jam rock.
- **Rubber Funk Bass**: the deep, rubbery envelope filter bass of 70s funk.

Filter notes (1V/oct):

- **Filter Melody**: the filter plays notes. Patch a sequencer or a keyboard's V/Oct into PDL: the root is E5 (659 Hz) on the vintage wah voicing, PEDAL changes it and RANGE transposes it in semitones. It sounds best on a sustained, bright sound, such as a chord, a pad or a distorted guitar.

#### Starter tips

Classic guitar wah: V, Q at its default, rock PEDAL with an expression pedal at PDL.
A slow sweep from heel to toe is the "cry"; parking it halfway gives the nasal, "stuck wah" tone.

Funky envelope filter: LP, PEDAL at 0, SENSE about 70%, RESPONSE fast, Q high.
Play with dynamics: soft notes stay dark, hard notes "quack".

Bass envelope filter: B or LP, RANGE a little to the left, MIX around 70% to keep the low end solid.

Auto-wah in time: patch your clock into CLK, LFO DEPTH about 50%, RATE on "1 per pulse" or "2 per pulse".

Filter melodies: set **"Pedal CV"** to **1V/oct**, patch a sequencer at PDL (for example *Mosaic* with the lane on 0V to 3V and an arpeggio pattern), choose LP or BP with Q high, and turn PEDAL until it shows the root note of your song.
The **Filter Melody** preset is ready for this: load it and patch your sequencer.

If the envelope filter barely moves, turn SENSE up; if it stays open all the time, lower PEDAL or SENSE.
Turning SENSE left with PEDAL at 0 does nothing: there is nowhere lower to go, so raise PEDAL first.

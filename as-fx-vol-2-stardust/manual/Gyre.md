*Gyre* is a stereo *drum echo*: a spinning magnetic drum with four playback heads, in the style of the classic Italian drum echoes of the 1960s.
The heads sit at fixed distances (1:2:3:4), so playing several at once gives rhythmic patterns that a single-head delay can't.
It adds a warm tube drive, a slight wobble from the spinning drum, and a Swell mode where the repeats pile up into a cloud.

- **TIME**: the speed of the drum, shown as the delay of head 4, the farthest one, from 30 milliseconds to 1 second. Heads 1, 2 and 3 repeat at 1/4, 2/4 and 3/4 of that time. The green LED at the top blinks at the delay of head 4. Turning TIME while the echoes ring bends their pitch, like a drum changing speed. With a clock patched, TIME picks a division of the clock instead.
- **HEADS**: picks which heads you hear, in 12 steps: 1, 2, 3, 4, 1+2, 2+3, 3+4, 1+3, 2+4, 1+2+3, 2+3+4 and 1+2+3+4. The single heads come first, then the patterns get busier. When MANUAL is on, HEADS does nothing.
- **MANUAL**: when on (yellow LED lit), the four head switches choose the heads instead of the HEADS knob.
- **DRIVE**: a tube preamp before the drum. Low settings are clean; turning it up rounds off the peaks and warms the repeats. The echo level stays about the same as you turn it.
- **TONE**: shapes the repeats, and each repeat gets more filtered than the last. Center is no filter. Turn left for darker repeats; turn right for thinner repeats.
- **FDBK**: how many repeats you hear, in Repeat and Swell. Above 100% the drum starts to feed itself and keeps sounding on its own. The red LED next to it lights when the repeats get loud enough to saturate.
- **WOW**: the wobble of the spinning drum. It gets faster with shorter times, as on a real drum, and the farther heads wobble more.
- **SPREAD**: places the heads in the stereo field. At 0 each side keeps its own echo; turned up, heads 1 and 3 move to the left and heads 2 and 4 to the right.
- **MIX**: the balance between your dry signal and the echoes. At 100% you hear only the echoes.

##### Heads

Each head has a **LEVEL** knob, a switch and a green LED that lights when the head is playing (brighter with a higher LEVEL).
LEVEL works with both HEADS and MANUAL.

The switches work only when MANUAL is on:

- **OFF**: the head is silent.
- **ON**: you hear the head, but it doesn't feed back: it repeats once.
- **FEED**: you hear the head and it feeds back into the drum (in Repeat mode), so its repeats keep coming.

With FEED and ON you can make patterns that the original machines couldn't: for example, head 4 feeding back for a steady pulse while heads 1 and 3 add single, non-repeating taps.

##### Mode

The **MODE** switch has three positions:

- **E** (Echo): one pass through the heads you picked, no feedback. FDBK does nothing.
- **R** (Repeat): the heads you hear feed back (with MANUAL on, only the heads on FEED), and FDBK sets how many repeats you get.
- **S** (Swell): all four heads feed back, whatever HEADS and the switches say, while you still hear only the heads you picked. The repeats pile up into a dense cloud, almost like a reverb.

When several heads feed back together, *Gyre* shares FDBK between them, so the echo builds the same way with one head or with four.

##### Clear

Press **CLEAR** to erase all the repeats at once.
A trigger at the **CLR** input does the same.

##### Inputs and outputs

TIME, HEADS, FDBK and MIX have CV inputs at the bottom of the panel.
Each voltage adds to its knob.

- TIME follows 1V/octave: +1V halves the delay time, -1V doubles it.
- HEADS: 0V to 10V covers all 12 steps. Send it a sequencer or a slow LFO to move through the patterns.
- FDBK and MIX: 10V covers the whole range.

The **L** and **R** inputs (marked **I**) take your signal.
With only L connected, both channels get your mono signal.
The **L** and **R** outputs (marked **O**) are the stereo output.

##### Clock

Patch a clock into **CLK** and the drum follows its tempo.
TIME now picks the delay of head 4, measured in clock pulses:

- 1/16, 1/8, 1/6 (triplet), 3/16 (dotted), 1/4, 1/3 (triplet), 3/8 (dotted), 1/2 pulse
- 2/3 (triplet), 3/4 (dotted), 1 pulse, 4/3 (triplet), 3/2 (dotted), 2 and 3 pulses

Hover over TIME to see the current choice.
TIME CV moves one step per volt.
If a division is longer than 1 second, *Gyre* uses the longest one that fits.
With TIME at 1 pulse and a quarter-note clock, the four heads fall on the four sixteenths of each beat.

A patch saved with a clock reopens at the same delay time, so the repeats don't bend while the clock gets going.

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.
By default the echoes keep ringing out after you bypass (see **"Bypass"** in Settings).

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.
With **Trails**, the repeats keep ringing after you bypass; Rack's bypass cuts them off at once.

##### Settings

Right-click the panel to set:

- **"Bypass"**: **Trails** (default) stops new sound from entering the drum but lets the repeats fade out naturally. **Cut** fades straight to the dry signal.
- **"Trails with high feedback"** (Trails only): with FDBK high the drum can feed itself and keep growing even after you bypass. **Fade out** (default) gently lowers the feedback after you bypass, so the repeats always die away; a Swell cloud rings for about 10 to 15 seconds. **Keep feeding back** leaves FDBK as it is: the echo can keep going until you press CLEAR or switch to Cut.

##### Notes

With MIX at 100% in Echo mode you still hear your sound once per head: those are the repeats, delayed by each head.
With a sustained sound, such as a pad, it can sound much like the dry signal.

**Watch your volume.**
With FDBK near or above 100%, especially in Swell, the repeats can build up and keep sounding on their own.
Turn your monitors down before exploring these settings, and be careful with headphones.
CLEAR is the quickest way to stop a runaway drum.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.

Classic sounds:

- **Drum Echo**: the basic drum echo, head 4 repeating.
- **Gallop**: heads 2, 3 and 4 together for a galloping rhythm.
- **Slapback Head**: a short single repeat from head 1, with some drive.
- **Dotted Eighth**: head 3 alone; with a clock it gives a dotted-eighth echo.
- **Rhythm Grid**: MANUAL pattern with heads 1 and 4 feeding back and head 3 tapping once.
- **Ghost Taps**: Echo mode with all four heads, each one louder than the last, so the repeats grow instead of fading.
- **Manual Cascade**: all four heads feeding back, each one softer than the last.
- **Swell Cloud**: Swell mode for a soft cloud behind your playing.
- **Endless Swell**: a dark, wide Swell that almost never fades.
- **Runaway Drum**: FDBK above 100%: the drum keeps singing on its own. Watch your volume.
- **Dub Drum**: thin, long repeats spread wide, for dub.
- **Lo-Fi Wobble**: a dark, wobbly, worn-out drum.
- **Bass Drum Echo**: a subtle echo for bass that keeps the low end clean.
- **Psych Ping-Pong**: heads 1 and 3 bouncing between left and right.

Classic styles:

- **Space Rock Echoes**: the drum echo of early-70s space rock.
- **Instrumental Twang**: the shimmering multi-head echo of early-60s instrumental guitar bands.

The factory presets set TIME in milliseconds.
If a clock is patched when you load Gallop, Dotted Eighth or Rhythm Grid, TIME jumps to 1 pulse instead, so they play in time with your patch.

#### Starter tips

Start with Drum Echo, then turn HEADS step by step to hear how the patterns change.

Patch a clock, set TIME to 1 pulse and try HEADS at 1+3 or 2+4 for rhythmic echoes that fit the song.

Send a sequencer or a slow LFO to the HEADS input to move through the patterns while you play.

Turn on MANUAL and mix FEED and ON switches: let one head carry the repeats while the others add single taps.

For ambient pads, start with Swell Cloud and raise FDBK slowly.

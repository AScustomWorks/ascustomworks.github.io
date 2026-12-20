*Facsimile* is a stereo echo with two vintage voices: the warm, dark repeats of an analog *bucket-brigade* (BBD) pedal, and the wobbly, saturated repeats of a tape echo.
It can play every repeat backwards, bounce them from side to side, freeze them into a loop, and lock to your tempo.

- **TIME**: the delay time, from 20 milliseconds up to 5 seconds (set by **"Max time"**, see Settings). The LED above it blinks at the delay time. Turning TIME while the echoes ring bends their pitch up or down, like a real analog delay. With a clock patched, TIME picks a division of the clock instead.
- **FDBK**: how many repeats you hear. At 0 there is a single repeat; at 100% the repeats never fade out.
- **FILTER**: shapes the repeats, and each repeat gets more filtered than the last. Center is no filter. Turn left for darker repeats; turn right for thinner, slightly resonant repeats, the classic dub sound.
- **MOD**: wow and flutter, the slow and fast pitch wobble of old delays. A little adds life; a lot sounds seasick.
- **AGE**: Tape mode only. From brand-new tape to a worn one: more wobble, duller highs, more hiss and saturation, and short random drops in level.
- **MIX**: the balance between your dry signal and the echoes. At 100% you hear only the echoes.
- **BBD / TAPE**: picks the voice. BBD repeats get darker as TIME gets longer, as in a real BBD pedal. Tape repeats have a warm low-end bump and tape saturation. Switching crossfades smoothly.
- **FWD / REV**: with REV, every repeat plays backwards. In REV, TIME goes up to half of **"Max time"**.
- **ST / P-P**: Stereo keeps each side in its own channel. Ping-pong bounces the repeats from left to right.

##### Hold and Clear

Press **HOLD** to freeze the repeats: new sound stops entering the echo, and what's already there loops without fading, until you press HOLD again.
The pad stays lit while Hold is on.
A gate at the **HOLD** input does the same while it's HIGH.

Press **CLEAR** to erase all the repeats at once.
A trigger at the **CLEAR** input does the same.

##### Inputs and outputs

TIME, FDBK, FILTER, MOD, AGE and MIX each have a CV input near their knob.
Each voltage adds to its knob.

- TIME follows 1V/octave: +1V halves the delay time, -1V doubles it.
- FDBK, MOD, AGE and MIX: 10V covers the whole range.
- FILTER: ±5V covers the whole range.

The jack linked to the **FWD / REV** switch is a gate: while it's HIGH, the direction flips to the opposite of the switch.

The **L** and **R** inputs (marked **I**) take your signal.
With only L connected (marked **MONO**), both channels get your mono signal.
The **L** and **R** outputs (marked **O**) are the stereo output.

##### Clock

Patch a clock into **CLOCK** and the delay time follows its tempo.
TIME now picks how long the delay is, measured in clock pulses:

- 1/16, 1/8, 1/6 (triplet), 3/16 (dotted), 1/4, 1/3 (triplet), 3/8 (dotted), 1/2 pulse
- 2/3 (triplet), 3/4 (dotted), 1 pulse, 4/3 (triplet), 3/2 (dotted), 2 and 3 pulses

Hover over TIME to see the current choice.
TIME CV moves one step per volt.
If a division is longer than **"Max time"**, *Facsimile* uses the longest one that fits.
When the tempo changes, the delay time glides to the new value, bending the pitch of the repeats like a tape machine changing speed.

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

- **"Max time"**: the longest delay TIME can reach: 1, 2 or 5 seconds (default). A shorter maximum gives TIME a finer range.
- **"Bypass"**: **Trails** (default) stops new sound from entering the echo but lets the repeats fade out naturally. **Cut** fades straight to the dry signal.
- **"Trails with high feedback"** (Trails only): with FDBK high the echo can feed itself and keep growing even after you bypass. **Fade out** (default) gently lowers the feedback over the next few repeats after you bypass (longer TIME, slower fade), so the repeats always die away. **Keep feeding back** leaves FDBK as it is, like a real pedal: the echo can keep going (or swell) until you press CLEAR or switch to Cut.

##### Notes

With MIX at 100% and FDBK at 0 you still hear your sound once: that's the single repeat, delayed by TIME.
With a sustained sound, such as a pad or a loop, it can sound just like the dry signal.
Stop the input and you'll hear it end one delay time later.

**Watch your volume.**
With FDBK near 100%, the repeats can build up and keep sounding on their own, especially with MIX high and FILTER turned right, where they sing in the midrange.
Turn your monitors down before exploring these settings, and be careful with headphones.
HOLD and CLEAR are the quickest way to tame a runaway echo.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.

Classic sounds:

- **Slapback**: a short, single repeat for rockabilly and vintage vocals.
- **Analog Repeats**: the warm, darkening repeats of a BBD pedal.
- **Tape Echo**: a classic tape echo with a little wobble.
- **Worn Cassette**: a tired, wobbly tape with dull highs.
- **Dub Ping-Pong**: thin, resonant repeats bouncing from side to side.
- **Reverse Swell**: backwards repeats that swell in behind your playing.
- **Endless Drone**: long repeats that never fade, building into a drone.

Classic styles:

- **Dotted Chime Echo**: the rhythmic dotted-eighth echo of 80s arena rock.
- **Galloping Echo**: a galloping dotted-eighth echo over muted strumming, from late-70s prog rock.
- **Ambient Tape Loops**: long, layered tape loops from 70s ambient experiments.
- **Dub Repeats**: the thin, resonant, almost endless repeats of 70s Jamaican dub. Move FILTER while it plays.
- **Stereo Canon**: long repeats that answer from the other side, like a 70s rock guitar canon.
- **Rockabilly Tape Slap**: a short, saturated tape slap with a touch of wear.
- **Shoegaze Reverse**: wobbly, backwards repeats that wash over the sound.
- **Tape Warble Lo-Fi**: a very worn, warbling tape for dusty, lo-fi textures.

The factory presets set TIME in milliseconds.
If a clock is patched when you load a factory preset, TIME jumps to the preset's division instead (for example, a dotted 3/4 pulse for Dotted Chime Echo and Galloping Echo), so it plays in time with your patch.

#### Starter tips

For a classic echo on guitar or synth, start with Tape Echo and set TIME to the song with a clock.

Use Dotted Chime Echo with a clock and play steady eighth notes: the echo fills in the sixteenths for you.

For a dub mix, start with Dub Repeats and turn FILTER and FDBK by hand while the music plays.

Press HOLD over a phrase you like to loop it, play over it, then press CLEAR when you're done.

Send a gate to the REV input from a sequencer to flip some phrases backwards.

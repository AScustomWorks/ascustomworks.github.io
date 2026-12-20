*Atlas* is a stereo compressor with three classic characters: the fast, punchy grab of a FET compressor, the slow, smooth leveling of an optical compressor, and the clean, precise control of a VCA compressor.
A needle meter shows how much it is compressing, a sidechain input lets another sound control it, and a ceiling limiter keeps the output from going over.

- **THRESHOLD**: the level where compression starts, from -40 dB to 0 dB (0 dB is a 5V peak, a full-level signal). Turn it left to compress more of your signal.
- **RATIO**: how strongly the signal is pushed down once it goes over THRESHOLD. What it does depends on the mode:
  - FET: five steps, **4:1**, **8:1**, **12:1**, **20:1** and **All**. All is the famous *all buttons in* setting: it compresses even harder than 20:1 and adds grit and distortion.
  - OPTO: has no effect. The optical mode always works at a gentle 3:1.
  - VCA: smooth, from 1:1 (no compression) to 20:1 (limiting).
- **MAKE UP**: adds 0 dB to +24 dB of volume after the compression, to bring back the level it takes away.
- **AUTO**: turns on automatic make up gain. The LED lights while it's on. *Atlas* raises the volume by itself as you lower THRESHOLD or raise RATIO, so you can compare settings without the louder one always sounding better. MAKE UP still adds on top.
- **ATTACK**: how fast the compression grabs when the signal goes over THRESHOLD, from 20 microseconds to 100 milliseconds. Short times tame every peak; longer times let the first hit of each note through, for more punch.
- **RELEASE**: how fast the compression lets go when the signal falls back, from 50 milliseconds to 2 seconds. Short times sound lively and can pump; long times sound smooth.
- **BLEND**: mixes the compressed sound with your dry signal, from 0% (dry only) to 100% (compressed only). In between you get *parallel compression*: the body and sustain of heavy compression, with the natural hits of the dry sound on top.
- **CEILING**: a limiter on the output. The output never goes over the level you set, from -12 dB to 0 dB. Fully right is Off. It's useful after a lot of MAKE UP, or on a full mix.
- **MODE**: picks the character. **FET** is fast and aggressive, great on drums, bass and vocals that need to cut. **OPTO** is slow and musical; it sets its own attack and release from what you play and sounds natural on bass, vocals and full mixes. **VCA** is clean and precise, the most transparent of the three, good for drum buses and mixes. Switching fades out and back in, with no clicks.

In OPTO mode, ATTACK and RELEASE don't set the times directly.
They make the optical response slower or faster, from half to twice its normal speed; the center is the classic response.
After a short, loud hit, OPTO lets go quickly.
After a long stretch of heavy compression, it lets go slowly, over a few seconds, like a real optical cell.

##### Meter

The needle meter works like a classic VU meter.
Press **METER** to choose what it shows; the **GR**, **I** and **O** LEDs show the choice.

- **GR**: gain reduction. The needle rests at 0 and moves left as *Atlas* compresses. A reading of -5 means the signal is 5 dB quieter.
- **I**: the input level.
- **O**: the output level.

On I and O, 0 on the scale is a sine wave of about 3.5V peak; the red zone means hot levels.

The meter face lights up in the color of the mode: cream for FET, amber for OPTO and blue for VCA.
When you switch modes, the color fades slowly from one to the other, like a lamp warming up.
The face stays lit when you dim the room brightness, so you can read the needle in a dark rack.

##### Sidechain

The jack at the top left, joined by the red line to **SIDE CHAIN**, is the sidechain input.
Connect another sound there and *Atlas* compresses your signal following that sound instead of its own.
The classic use is a kick drum: the bass or the pads duck on every kick.
Without a cable, *Atlas* listens to its own input.
The sidechain is mono.

- **HP**: cuts the low end of the sound that controls the compression, from 20 Hz to 500 Hz. Fully left is Off. Turn it up so heavy bass doesn't make the compressor pump. It only changes what *Atlas* listens to, not the sound you hear.
- **LISTEN**: sends the sound the compressor is listening to (after HP) to the outputs, so you can hear what the HP knob is doing. The LED lights while it's on. Turn it off when you're done, or you won't hear your signal.

##### Inputs and outputs

The **L** and **R** inputs on the left take your signal.
With only L connected (marked **MONO**), both channels get your mono signal.
The **L** and **R** outputs on the right are the stereo output.

The jack at the top right, joined by the red line to the meter, is the gain reduction output: 0V to 10V for 0 dB to 20 dB of reduction.
Use it to make other modules follow the compression: for example, open a filter or move a pan as *Atlas* ducks.

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.

##### Notes

With MAKE UP at 0 and AUTO off, *Atlas* is never louder than your input: compression only lowers the level.

Both channels are always compressed together, so the stereo image stays in place.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.

Everyday settings:

- **Bass Glue**: gentle FET compression that evens out a bass line.
- **Slap Tamer**: fast FET compression that controls slap and pop peaks without killing the attack.
- **Smooth Bass**: the warm, even optical sound on bass.
- **Vocal Leveler**: optical leveling for voices and solo instruments, with the sidechain HP on.
- **Drum Bus Glue**: light VCA compression that makes a drum kit sound like one instrument.
- **Master Bus**: very light VCA compression with a ceiling, for a full mix.

Character settings:

- **Parallel Drums**: crushed drums mixed with the dry kit for punch and body.
- **Kick Duck**: the bass gets out of the way of every kick. Connect the kick to the sidechain input.
- **All Buttons Smash**: the all buttons in setting at full force: dirty, aggressive and very compressed.
- **Brickwall**: a hard limiter that stops the output at -0.5 dB.

Classic styles:

- **Big Room Drums**: the huge, breathing room drums of 70s hard rock.
- **Disco Funk Chops**: the tight, even rhythm guitar of late-70s disco.
- **Floating Clean Sustain**: the long, smooth clean sustain of slow 70s space-rock solos.
- **French House Pump**: the pumping sound of late-90s French house. Connect the kick to the sidechain input.

#### Starter tips

Start with THRESHOLD at 0, then turn it left until the needle on GR moves 3 dB to 6 dB on the loudest notes.
That is plenty for most sounds.

Not sure which mode to use? Try OPTO first: it's the hardest to make sound bad.

For drums with more punch, raise ATTACK until the hits snap through, then lower BLEND to bring back some of the dry kit.

For sidechain ducking, connect the kick to the sidechain input, use VCA with a high RATIO and set RELEASE so the sound comes back just before the next kick.

#### Expert tips

Patch the gain reduction output into a filter cutoff for an auto-wah that follows how hard you play.

AUTO adds back half of the reduction that a full-level signal (5V peak) would get:

```
auto gain (dB) = -THRESHOLD × (1 - 1 / RATIO) × 0.5
```

It adds back only half on purpose: quieter signals are compressed less, so adding back all of it would make them louder than the bypassed signal.

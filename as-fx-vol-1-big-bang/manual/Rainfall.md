*Rainfall* is a stereo reverb with three classic types: a spring tank, a plate and a hall, each with three voicings.
Drive the spring until it drips, kick the tank with CRASH, or wash a pad in a long cathedral tail.

- **DWELL**: how hard your signal hits the reverb. From fully left to the center it brings the reverb in, from nothing to its normal level. Above the center the reverb gets driven harder: more grit and, on the spring, more of its famous *drip*, while the volume only rises a little (about 2 dB at fully right). The LED next to DWELL lights when the drive starts to saturate.
- **DECAY**: how long the tail lasts. The range depends on the type: Spring from 0.5 to 6 seconds, Plate from 0.5 to 8 seconds and Hall from 1 to 15 seconds. The tooltip shows the time for the selected type.
- **MIX**: the balance between your dry signal and the reverb. At 100% you only hear the reverb, which is what you want when *Rainfall* sits in a send. The volume stays even as you turn it.
- **PRE-DELAY**: a short pause before the reverb starts, from 0 to 100 milliseconds. A little pre-delay keeps vocals and drums clear in front of the tail.
- **LOW CUT**: removes low end from the reverb, from Off (fully left) up to 500 Hz. Use it to keep the tail from muddying bass and kick drum. Your dry signal is not touched.
- **HIGH CUT**: removes highs from the reverb, from 1 kHz up to Off (fully right). Turn it left for a darker, more vintage tail. Your dry signal is not touched.
- **TYPE**: picks the reverb. Switching fades the reverb out and back in, with no clicks; the old tail is cut.
	- **SPRING**: the metallic, bouncy sound of a guitar amp's spring tank.
	- **PLATE**: the smooth, bright and dense sound of a studio plate.
	- **HALL**: a room, from small to huge.
- **VOICING**: three flavors for each type. The labels next to the switch list them as Spring / Plate / Hall, and the tooltip shows the name for the selected type. Switching fades like TYPE does.
	- Top (**A**, **B**, **R**): Spring *Amp*, a short, bright tank like the one inside a guitar amp. Plate *Bright*. Hall *Room*.
	- Middle (**'63**, **C**, **H**): Spring *'63*, the long tank of the classic separate reverb unit, very drippy, the surf sound. Plate *Classic*. Hall *Hall*.
	- Bottom (**S**, **D**, **C**): Spring *Studio*, three springs per side, denser and darker. Plate *Dark*. Hall *Cathedral*.
- **CRASH**: kicks the tank, like bumping a guitar amp with its spring reverb on. It works on Spring and Plate (a metallic, gong-like hit on the plate); Hall ignores it.

##### Inputs and outputs

Four CV inputs sit under the knobs, each linked by a line to its knob: DWELL, LOW CUT, MIX and HIGH CUT.

- The DWELL and MIX CV inputs add their voltage to the knob: 10V covers the whole range.
- The LOW CUT and HIGH CUT CV inputs follow 1V/octave: +1V moves the cut one octave up. The result always stays inside the knob range.

A trigger at the CV input under **CRASH** kicks the tank.
Its voltage sets how hard: 10V is the strongest hit, a lower voltage a softer one.
The button hits at about the same strength as a 7V trigger.

The **L** and **R** inputs (marked **I**) take your signal.
With only L connected (marked **MONO**), both channels get your mono signal.
The **L** and **R** outputs (marked **O**) are the stereo output.
The reverb is always stereo, even from a mono input.

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.
With **Trails**, the reverb tail keeps ringing after you bypass; Rack's bypass cuts it off at once.

##### Settings

Right-click the panel to set:

- **"Bypass"**: **Trails** (default) or **Cut**. With Trails, the reverb stops taking new sound when you bypass, but the tail keeps ringing out over your dry signal. With Cut, the reverb fades out with the bypass.

##### Notes

With DWELL at the center and MIX at 100%, every type and voicing sounds about as loud as the bypassed signal.
A reverb tank reacts to the notes you play, so some songs or instruments sound a little louder or softer than others.

The spring tank doesn't carry deep bass, like a real one: on bass guitar the spring tail sounds lighter than the plate or the hall.

Very long tails with DWELL fully right and a loud, sustained input can build up a lot of level.
*Rainfall* gently limits the reverb so it never goes past about 12V.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.

Spring:

- **Amp Spring Splash**: the short spring of a guitar amp, for clean and crunchy guitar.
- **Surf Tank Drip**: the long tank driven hard, for surf guitar.
- **Studio Spring**: a dense, darker spring that sits well on any instrument.
- **Dub Spring Throw**: a long, dark spring for dub. Hit CRASH or open MIX with CV for reverb throws.

Plate:

- **Bright Vocal Plate**: a short, bright plate with a little pre-delay, for vocals and leads.
- **Classic Plate**: the all-purpose studio plate.
- **Dark Snare Plate**: a short, dark plate for snare and percussion.
- **Bass-Safe Plate**: a plate with the lows cut, so bass and kick stay solid.

Hall:

- **Small Room**: a short, natural room.
- **Concert Hall**: a three-second hall with a little pre-delay.
- **Cathedral Wash**: a nine-second cathedral.
- **Ambient Infinite**: a fifteen-second, dark tail for pads and drones.

Classic styles:

- **Surf Drip**: the wet, drippy spring of 60s surf guitar.
- **Dub Spring Crash**: the kicked spring tanks of 70s dub mixes.
- **Stairwell Drums**: a huge stairwell drum room from 70s hard rock.
- **Ambient Cathedral**: the endless spaces of 70s ambient music.

#### Starter tips

Pick the type and voicing first, then set DECAY and MIX.

On guitar, try Spring '63 with DWELL around three quarters for the classic surf drip.

If the reverb muddies the mix, turn LOW CUT up until the low end feels clean again.

If the reverb sounds too bright or harsh, turn HIGH CUT down.

Use Hall Room with a short DECAY and low MIX to put a dry sound in a real space without hearing an obvious reverb.

#### Expert tips

Patch an envelope to the MIX CV to open the reverb only at the end of a phrase, a classic dub *throw*.

Send a clock divider or a sequencer gate to the CRASH input for rhythmic tank hits; vary the voltage for accents.

Patch a slow LFO to the HIGH CUT CV for a tail that keeps getting darker and brighter.

Put *Rainfall* in a loop of [*Ouroboros*](Ouroboros.md#manual) after a distortion like *Kaiju* or [*Monolith*](Monolith.md#manual) for a full amp-style chain.

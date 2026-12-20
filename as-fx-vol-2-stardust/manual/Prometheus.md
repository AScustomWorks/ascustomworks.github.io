*Prometheus* is a tube amp simulator with six voicings: three classic guitar amps, a modern high gain amp and two bass amps.
It is only the amp, with no speaker cabinet: patch its output into [*Crucible*](Crucible.md#manual) or *Pandora* to hear it through a cabinet.
The knobs work like on a real amp: GAIN and MASTER change the volume and the amount of distortion, and the tone controls interact with each other.

With every knob at 12 o'clock, each voicing sounds like its amp with its own knobs at the middle.

- **INPUT**: the level going into the amp, from -12 dB to +12 dB. Use it to match a real guitar or bass coming from your audio interface: turn it up if the amp sounds too clean, down if it distorts too soon. Turned up, it pushes the amp harder, like a clean boost pedal in front of it.
- **GAIN**: how hard the preamp is driven. While the preamp is clean it also makes it louder; once it distorts, turning it up adds distortion and sustain, not volume.
- **MASTER**: the power amp drive. Turn it up for more volume and, near the top, the warm compression and distortion of a power amp pushed hard. The red LED at the top of the controls lights while the power amp distorts.
- **BASS**, **MID** and **TREBLE**: the tone controls of each amp, on a 0 to 10 scale. In the guitar voicings they interact like on the real amps: with all three at 0 the amp is almost silent. In the bass voicings each one cuts below the center and boosts above it.
- **PRESENCE**: adds or removes the upper highs after the tone stack. At the center it is neutral.
- **SAG**: how much the volume dips and swells when you hit hard, like a tube power supply. Fully left there is none; at the center it is the amount of the real amp; fully right it is spongy and compressed.
- **LEVEL**: the output volume. At the center it doesn't change the sound; fully left is silent, fully right is +6 dB.
- **VOICING**: picks the amp. Switching fades out and back in, with no clicks.
	- **A** (American Clean): a bright, clean amp with lots of headroom, in the style of a classic American combo.
	- **B** (British Chime): a bright class A amp that breaks up early, with a chiming top end. Here **MID** becomes **CUT**: it takes away highs from the power amp, and it rests fully left.
	- **BC** (British Crunch): the crunch of a classic British stack, for rock rhythm and leads.
	- **M** (Modern High Gain): four gain stages, with the lows trimmed before the distortion so palm mutes stay tight. Long sustain for metal and modern leads.
	- **BR** (Bass Rock): a big, powerful tube bass amp. Clean and full at the center, with a growling midrange when you push GAIN and MASTER.
	- **BV** (Bass Vintage): a small, round studio bass amp that saturates softly and early.

Each voicing remembers its own MID (or CUT) position, so going from Chime with CUT at 0 to another voicing doesn't leave MID at the bottom.
The other knobs keep their position, so you can compare voicings with the same settings.

##### Inputs and outputs

The **L** and **R** inputs (marked **I**) take your signal.
With only L connected, both channels get your mono signal.
The **L** and **R** outputs (marked **O**) are the stereo output.

The **GAIN** CV input adds its voltage to the GAIN knob: 10V covers the whole range.

The **VOICING** CV input moves to the next voicing on each trigger, after Bass Vintage back to American Clean.
In the context menu you can change it to select the voicing directly by voltage (see Settings).

##### Bypass

Press the **BYPASS** pad to bypass the amp; it stays down while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.

##### Settings

Right-click the panel to set:

- **"Reset knobs (keep voicing)"**: puts every knob back at its default and keeps the voicing you are on. It can be undone.
- **"Oversampling"**: **2x**, **4x** (default) or **8x**. Higher settings keep the distortion smoother on high notes, but use more CPU. Use 2x if you run many copies of *Prometheus*.
- **"Voicing CV"**: **"Trigger: next voicing"** (default) or **"Select: 1 V per voicing"**. In Select mode the voltage picks the voicing: 0V American Clean, 1V British Chime, 2V British Crunch, 3V Modern High Gain, 4V Bass Rock, 5V Bass Vintage. The VOICING knob follows the CV, and keeps the last voicing when you remove the cable.

Randomize changes the knobs of the amp you are on: it leaves VOICING, INPUT and LEVEL alone, so it doesn't jump to another amp or to a very different volume.

##### Notes

*Prometheus* has no cabinet.
Without one, a distorted amp sounds harsh and fizzy: that is normal, it's what a real amp sounds like straight from its output.

As on a real amp, the volume changes with GAIN and MASTER and between voicings.
At the center every voicing sounds about as loud as the bypassed signal.
Bass Rock is clean at the center: as you turn GAIN and MASTER up it growls more, and its volume rises gently, so it doesn't jump far above the bypassed signal.

British Chime has less gain than the others, like the real amp.
To push it further, turn INPUT up, or put a drive pedal such as *Kaiju* or *Monolith* in front of it.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.
If a preset sounds too clean or too distorted, adjust INPUT first.
They keep the natural volume of the amp, so some are louder than others: use LEVEL to match them.

Guitar:

- **Sparkling Clean**: a bright, glassy clean sound.
- **Warm Jazz Clean**: a dark, round clean sound for jazz chords.
- **Jangle Chime**: the bright jangle of 60s British pop.
- **British Invasion Drive**: the chiming amp pushed into breakup.
- **Classic Rock Crunch**: crunchy rhythm with the mids forward.
- **Hot Rod Lead**: a hot, singing crunch for solos.
- **Tight Metal Rhythm**: tight, modern high gain for rhythm parts.
- **Singing Lead**: high gain with the mids forward, for leads that sustain.

Bass:

- **Clean Rock Bass**: a full, clean tube bass sound.
- **Rock Bass Growl**: the growling midrange of a big bass amp pushed hard.
- **Round Vintage Bass**: a warm, round bass with soft highs.
- **Vintage Bass Grit**: the small vintage amp saturating.

Classic styles:

- **Glassy Blues Clean**: the clean tone of modern blues-pop ballads.
- **Arena Chime**: the chiming rhythm of 80s arena rock. Add a dotted eighth note delay, like *Facsimile*.
- **Brown Crunch**: the warm, saturated crunch of late-70s hard rock.
- **Thrash Scooped Rhythm**: the scooped rhythm of 80s and 90s metal.
- **Prog Bass Growl**: the bright, growling bass of 70s and 80s prog rock.
- **Soul Bass Thump**: the round, dark bass of 60s and 70s soul.

#### Starter tips

Always put a cabinet after *Prometheus*: [*Crucible*](Crucible.md#manual) for a cabinet you can shape, or *Pandora* for your own impulse responses.

Start with every knob at the center, pick the voicing, and set GAIN for the amount of distortion you want.
Then shape the sound with BASS, MID and TREBLE, and use LEVEL to match the volume.

For a real guitar or bass, set INPUT so that American Clean with GAIN at the center is clean but breaks up a little when you dig in.

#### Expert tips

Turn GAIN down and MASTER up for the sound of a vintage amp cranked to the limit: the power amp does the distortion and it reacts more to your playing.

Patch an envelope follower to the GAIN CV for an amp that distorts more the harder you play.

With "Select: 1 V per voicing", a sequencer such as *Mosaic* can change the amp on every scene.

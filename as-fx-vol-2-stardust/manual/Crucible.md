*Crucible* is a speaker cabinet simulator: it turns the harsh, fizzy sound of an amp or a distortion into the sound of a miked cabinet.
Instead of fixed recordings of a cabinet, you build it with knobs: the speaker, the size and back of the cabinet, and two microphones you can place anywhere on the speaker.
Put it after [*Prometheus*](Prometheus.md#manual) or after a drive pedal.

With the default settings it sounds like a classic American 2x12" combo with an open back, miked close with a dynamic and a condenser mic.

##### The screen

The screen shows the two microphones, the cabinet and the speaker seen from the front.

- **A** and **B**: click a microphone icon on the row of mic A or mic B to choose its type. The selected icon lights green.
	- **Dynamic**: the classic close mic on a guitar cabinet, with forward mids.
	- **Ribbon**: warm and smooth, with soft highs.
	- **Condenser**: detailed and airy, with more highs.
- **Cabinet**: click one of the six cabinets: **2x12"**, **4x12"**, **1x12"**, **1x15"**, **2x10"** and **4x10"**. Fewer and smaller speakers sound tighter and more focused; more speakers sound bigger and fuller.
- **Speaker**: the orange cross is mic A and the blue cross is mic B. They move as you turn **MIC POS**, from the center of the speaker to its edge, and **DISTANCE A** and **DISTANCE B** show how far each mic is from the speaker, in inches.
- **SPEAKER** and **CAB BACK**: the speaker you are using, and whether the back of the cabinet is open or closed.

Press **CTL-RSP** (controls / response) to switch the screen to the response view, and press it again to come back.

- The orange line is mic A, the blue line is mic B, and the white line is what you hear, with BLEND applied.
- Behind them, two averaged lines show your signal: **IN** (gray) is what comes into *Crucible*, **OUT** (green) is what goes out. Where OUT falls below IN, the cabinet is taking that part of your sound away.
- In the response view the microphones and cabinets can't be clicked; switch back to choose them.

##### Controls

- **SPEAKER**: picks the speaker, **A** to **F**. Each one has the character of a classic speaker, and the cabinet decides how many there are and their size.
	- **A** (American): clean and bright, with a firm low end.
	- **B** (British Chime): the chiming highs of a classic British combo.
	- **C** (British Crunch): the warm, mid-heavy speaker of a classic British stack.
	- **D** (Modern): tight lows and a strong upper midrange for high gain.
	- **E** (Bass Rock): a big bass cabinet with a horn, so the highs of the strings come through.
	- **F** (Bass Vintage): a round, warm bass speaker with soft highs, without a horn.
- **CAB SYNC**: while it is on (green LED), turning SPEAKER also picks the cabinet that goes with it, and the label reads **SPEAKER/CAB**. American and British Chime get a 2x12" open back, British Crunch and Modern a 4x12", Bass Rock a 4x10" and Bass Vintage a 1x15". Turn it off to keep your cabinet while you try other speakers; the label reads **SPEAKER**. It never changes the cabinet when a patch or a preset loads.
- **CAB BK**: opens or closes the back of the cabinet. A closed back gives a tighter, punchier low end; an open back sounds more airy and spread out, with less bass. The 4x12" only exists with a closed back, so this button doesn't change it and the screen shows N/A.
- **MIC POS A** and **MIC POS B**: where each microphone points, from the center of the speaker (0%, brightest) to its edge (100%, darkest). The default is 30%.
- **MIC DIST A** and **MIC DIST B**: how far each microphone is from the speaker, from 0.5" to 12". Close up there is more low end; farther away it sounds more open and less boomy. The default is 1".
- **BLEND**: the mix of the two microphones, from only mic A (fully left) to only mic B (fully right). With the mics at different distances, blending them changes the tone, like moving a mic on a real cabinet: try small changes of MIC DIST B with BLEND at the center.
- **PUSH**: drives the speaker harder, for the soft compression and grit of a speaker pushed to its limit. The red LED next to it lights while the speaker saturates. How much it saturates also depends on how loud your signal is.
- **LEVEL**: the output volume. At the center it doesn't change the sound; fully left is silent, fully right is +6 dB.

##### Inputs and outputs

The **L** and **R** inputs (marked **I**) take your signal.
With only L connected, both channels get your mono signal.
The **L** and **R** outputs (marked **O**) are the stereo output.

The **PUSH** and **BLEND** CV inputs add their voltage to the knob of the same name: 10V covers the whole range.

##### Bypass

Press the **BYPASS** pad to bypass the cabinet; it stays down while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.

##### Settings

Right-click the panel to set **"Mic output"**:

- **"Blend (mono compatible)"** (default): BLEND mixes the two microphones and both outputs carry the mix.
- **"A left - B right (Blend off)"**: mic A goes to the left output and mic B to the right output, for a wide stereo cabinet. BLEND has no effect. With a stereo input, mic A takes the left channel and mic B the right one.

##### Notes

Every speaker, cabinet and microphone sounds about as loud as the bypassed signal, so you can compare them without touching LEVEL.

*Crucible* is only the cabinet and the microphones, with no room.
For the sound of a room around the cabinet, add a short reverb after it, like *Rainfall*.
To use recordings of real cabinets instead, use *Pandora*.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.
They have the same names as the presets of [*Prometheus*](Prometheus.md#manual): load the preset with the same name in both modules for a complete amp and cabinet sound.
If PUSH sounds too dirty or too clean, adjust it first.

Guitar:

- **Sparkling Clean**: an open-back 2x12" with a close dynamic mic and a condenser farther back.
- **Warm Jazz Clean**: a 1x12" combo with a single ribbon mic, dark and round.
- **Jangle Chime**: the British Chime speaker in an open 2x12", with plenty of air.
- **British Invasion Drive**: the British Chime speaker pushed a little, with a dynamic and a ribbon mic.
- **Classic Rock Crunch**: a 4x12" with British Crunch speakers, dynamic and ribbon mics.
- **Hot Rod Lead**: the same 4x12", miked a little darker and slightly pushed, for solos.
- **Tight Metal Rhythm**: a 4x12" with Modern speakers and a single dynamic mic near the center.
- **Singing Lead**: the Modern 4x12" with a dynamic and a ribbon mic, smoother for leads.

Bass:

- **Clean Rock Bass**: the Bass Rock 4x10" with a close dynamic mic and a condenser farther back.
- **Rock Bass Growl**: the Bass Rock 4x10" pushed for growl.
- **Round Vintage Bass**: the Bass Vintage 1x15" with dynamic and ribbon mics.
- **Vintage Bass Grit**: the Bass Vintage 1x15" pushed, with a single dynamic mic.

Classic styles:

- **Glassy Blues Clean**: the clean tone of modern blues-pop ballads.
- **Arena Chime**: the chiming rhythm of 80s arena rock. Add a dotted eighth note delay, like *Facsimile*.
- **Brown Crunch**: the warm, saturated crunch of late-70s hard rock.
- **Thrash Scooped Rhythm**: the scooped rhythm of 80s and 90s metal.
- **Prog Bass Growl**: the bright, growling bass of 70s and 80s prog rock.
- **Soul Bass Thump**: the round, dark bass of 60s and 70s soul.

#### Starter tips

Leave CAB SYNC on and turn SPEAKER to the letter of the amp you are using: A to F follow the voicings of [*Prometheus*](Prometheus.md#manual), so each amp gets its usual cabinet.
With American, try other cabinets by hand: the 4x10" with an open back for a brighter combo with more mids, or the 1x12" for a small combo.

Start with one microphone: set BLEND fully left and move MIC POS A.
Toward the center the sound gets brighter and more cutting; toward the edge it gets darker and softer.

If the low end sounds boomy, move the mic farther away with MIC DIST, or switch the cabinet to an open back with CAB BK.

#### Expert tips

Set mic B a few inches behind mic A and turn BLEND slowly: the two mics cancel and reinforce different frequencies, like moving a second mic on a real cabinet.
Small distance changes make big tone changes, so try them before reaching for an EQ.

Choose "A left - B right (Blend off)" and use two different mics for a wide stereo cabinet from a mono amp.

Patch an envelope follower to the PUSH CV so the speaker breaks up more when you play harder, or an LFO to the BLEND CV for a slowly moving tone.

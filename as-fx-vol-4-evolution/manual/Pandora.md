*Pandora* is a speaker cabinet simulator that plays your own cabinet *impulse responses* (IRs): small WAV files that capture how a real cabinet and microphone sound.
Place it after an amp or a distortion to turn a harsh, fizzy sound into the sound of a miked cabinet.
It holds six IRs, plays two of them at once, and blends between them.

##### The screen

The screen shows six rows, one IR each, and the frequency response below them.

- **A** and **B**: click the letter on a row to play that row's IR in slot A or slot B. The active A is amber and the active B is cyan. Clicking a letter also selects that row.
- **Row number and name**: click to select the row; the selected row is highlighted. Double-click the number or the name to load an IR into that row.
- **Small text at the right of a row**: shows when the row has something to know about:
	- **Ø**: polarity inverted.
	- **+0.50** (for example): aligned, in milliseconds.
	- **trim**: the file was longer than 500 milliseconds and only its first 500 milliseconds are used.
	- **moved**: the original WAV file was moved or deleted, so *Pandora* plays the copy saved with the patch.
	- **missing**: the file could not be found anywhere; load it again.
- **Frequency response**: the amber line is IR A, the cyan line is IR B, and the white line is what you hear, with BLEND, LO CUT and HI CUT applied.

Press **C-R** (controls / response) to switch the screen to the response view, and press it again to come back to the rows.

- The curves of IR A, IR B and the result fill the whole screen, so the differences between IRs are easier to see.
- Behind them, two averaged lines show your signal: **IN** (gray) is what comes into *Pandora*, **OUT** (light blue) is what goes out. Both use the same scale, so where OUT falls below IN, the cabinet is taking that part of your sound away.
- The lines follow your playing, averaged over about a second. When the input goes silent they sink to the bottom.
- In the response view the rows can't be clicked; switch back to the rows to load or pick IRs.

Right-click a row to open its menu:

- The file details: mono or stereo, sample rate and length.
- **"Load IR..."**: pick a WAV file for this row.
- **"Invert polarity"**: flips the IR upside down. Use it when blending two IRs sounds thin or hollow instead of fuller.
- **"Align"**: delays this IR by up to 2 milliseconds. Two IRs recorded with microphones at different distances can sound hollow when blended; move this slider until the blend sounds full.
- **"Clear row"**: empties the row.

##### Controls

- **◀ ▶** (next to **IR**): load the previous or next WAV file in the same folder into the selected row. This is the fast way to audition a folder full of IRs. Click A or B on a row first, then use the arrows to try the IRs for that slot.
- **BLEND**: mixes IR A and IR B. Fully left plays only A, fully right plays only B. The volume stays even across the knob, so the middle is not louder or quieter than the ends.
- **LO CUT**: removes low end, from 20 Hz to 300 Hz. Fully left is off.
- **HI CUT**: removes high end, from 2 kHz to 20 kHz. Fully right is off. Use LO CUT and HI CUT to tighten a boomy cabinet or soften a bright one.
- **LEVEL**: the output volume. At noon the level is unchanged (0 dB); turn it up for up to +6 dB, or down all the way to silence.
- **MIX**: the balance between your original signal and the cabinet sound. At 100% you hear only the cabinet.
- **Saturation LED** (next to LEVEL): lights red when the output gets too hot (above 10V). Past that point the output is gently rounded off, so it never clips hard. If it lights often, turn LEVEL down.

##### Inputs and outputs

The **L** and **R** inputs (marked **I**) take your signal.
With only L connected, both channels get your mono signal.
With a stereo IR, the left and right outputs get the IR's left and right sides, so a mono guitar becomes a wide stereo sound.
The **L** and **R** outputs (marked **O**) are the stereo output.

The **BLEND** CV input adds its voltage to the BLEND knob: 0V to 10V covers the whole range.
Patch an LFO to it to sweep slowly between two cabinets, or an expression pedal to move between them as you play.

The **HI CUT** CV input moves the HI CUT frequency at 1V/octave.
Patch an envelope to it to make the cabinet brighter when you play harder.

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at the jack below it does the same.
The change fades smoothly, so there are no clicks.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.

##### Loading IRs

*Pandora* reads WAV files, mono or stereo, at any sample rate.
Cabinet IRs come in many free and commercial packs; most are 200 milliseconds or shorter.

With no IR in A or B, the signal goes through unchanged.
An empty row in only one slot plays nothing from that slot, so BLEND then only changes the volume of the other IR.

The IRs are saved with the patch, so a patch opens with its IRs even on another computer, or after you move or delete the WAV files.
If the WAV file is inside your user folder, the patch stores its location relative to that folder, so another computer with the same folders finds it too, and ◀ ▶ keep working there.
Presets, duplicated modules and copy-paste keep their IRs too on your computer.
A preset shared with someone else finds its IRs only if they have the same WAV files in the same place.

Initialize (right-click the panel) empties all six rows; Undo brings them back.

##### Settings

Right-click the panel to set:

- **"Load IR into row N..."**: loads a WAV file into the selected row.
- **"Normalize IR levels"**: on by default. IR files come at very different volumes; with this on, every IR plays at the same perceived volume as your input signal, so switching IRs or blending them doesn't jump in level. Turn it off to hear each IR at the volume it was recorded. Saved with the patch.

#### Starter tips

- Put *Pandora* after an amp simulator or a distortion. A distortion straight into a speaker output sounds buzzy; the cabinet is what makes it sound like a real amp.
- Load a folder of IRs, select a row and step through them with ◀ ▶ while you play. When you find one you like, click A or B on another row and keep looking.
- Blend a close, bright microphone IR (A) with a distant or darker one (B) for a fuller sound. If the blend sounds thin, turn on **"Invert polarity"** on one of the rows, or try **"Align"**.

#### Expert tips

- With **"Normalize IR levels"** on, the IR level is matched with pink noise, between 80 Hz and 8 kHz.
- Changing IRs, or the IR in a slot, crossfades over 20 milliseconds, so you can switch while playing.

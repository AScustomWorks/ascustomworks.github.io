*Crux* is a stereo crossover: it splits your sound into a low band and a high band, gives each band its own effects loop, and mixes them back together.
Use it to put a fuzz only on the highs while the lows stay clean and solid, a compressor only on the lows, or a reverb that doesn't wash out the bass.

- **FREQ**: the *crossover frequency*, where the low band ends and the high band begins. The tooltip shows it in Hz.
- **RANGE**: each press switches the range of FREQ between **GTR** and **BASS**; the lit LED shows the active range.
	- **GTR** (guitar): 150 Hz to 4 kHz. At the center, about 775 Hz.
	- **BASS**: 40 Hz to 800 Hz. At the center, about 180 Hz.
- **LVL LOW** and **LVL HIGH**: the volume of each band in the mix, from -24 dB to +12 dB. At the center the band is unchanged; all the way down the band is off.
- **LOOP**: on by default, with its yellow LED lit. Turn it off to hear that band clean, without the effect patched to its loop, even with the cables in place. Use it to compare each band with and without its effect.
- **SOLO**: listen to one band alone, with its red LED lit. Only one band can be soloed at a time: if Low is soloed and you solo High, you hear High alone; turn High's solo off and Low comes back. The LED shows the band you are hearing.

LVL, LOOP and SOLO only change the mix at **O**: the sends keep the same signal, so the effects in the loops always get the same input, and a reverb or delay tail keeps ringing when you solo the other band.

The two bands add back up to your original sound at any FREQ setting: with nothing patched to the loops, **O** sounds like the input.

##### Inputs and outputs

The **L** and **R** inputs (marked **I**) take your signal.
With only L connected, both channels get your mono signal.

The **SND** outputs send each band to an effect: **L** for the low band, **H** for the high band, each one with a left and a right jack.
Patch the effect's output back to the matching **RTN** inputs.
With only the left return connected, a mono effect feeds both channels of that band.
A band with nothing at its returns plays clean.

The **L** and **R** outputs (marked **O**) are the two bands mixed back together.

The CV input under **FREQ** moves the crossover frequency: 0V to 10V covers the whole range, added to the knob.
-5V to 5V also works.
The frequency never leaves the active range.
The LED above FREQ lights while this CV is moving the frequency; a steady voltage leaves it dark.

The CV inputs next to each **SOLO** button solo that band from a sequencer (see Settings).

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.
While bypassed, the sends keep working, so the effects in the loops don't lose their signal.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.

##### Settings

Right-click the panel to set:

- **"Slope"**: how steep the split between the bands is.
	- **LR4 (24 dB/oct)**: the default. A sharp split: each effect gets almost nothing from the other band. Best for distortion and compression.
	- **LR2 (12 dB/oct)**: a gentle split, with more overlap between the bands. Best for reverb, delay and chorus, where a softer change sounds more natural.
- **"Solo CV"**: how the SOLO CV inputs work.
	- **Gate**: the default. The band is soloed while the voltage is HIGH (above 1V), together with its button.
	- **Trigger**: each trigger turns the SOLO button on or off, like a click.

Both settings are saved with the patch.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.

With nothing patched to the loops, every preset sounds like the input.
Each preset sets the split for the effects named below; patch them into the loops.

Guitar (GTR range):

- **Gtr Fuzz on Top**: fuzz or overdrive on the high loop only, so the lows stay clean and solid.
- **Gtr Clean Lows Crunch Highs**: a light overdrive on the high loop, so chords don't get muddy.
- **Gtr Dry Lows Wet Highs**: reverb or delay on the high loop, so the lows stay dry.
- **Gtr Shimmer Air**: a long reverb or a chorus on the high loop, only on the sparkle.
- **Gtr Low Comp**: a compressor on the low loop, for even palm mutes.

Bass (BASS range):

- **Bass Octave Split**: an octave up and a fuzz on the high loop, with clean lows underneath, for two-piece rock bands.
- **Bass Grit**: overdrive on the high loop, so the bass cuts through the mix.
- **Bass Sub Comp**: a compressor on the low loop, only on the sub.

#### Starter tips

Start with nothing in the loops and move FREQ: the sound shouldn't change.
Then patch one effect into one loop and move FREQ to choose which part of your sound it gets.

Solo a band to hear exactly what goes into its effect, then use LOOP to compare the band with and without it.

#### Expert tips

To sequence the solo, use a CV output from your sequencer (0V or 10V on each step), or a gate output with tied steps.
Plain gates go LOW between steps, so the solo would drop out on every step.

Each cable adds a tiny delay, and *Crux* delays the clean bands to match one module in a loop, so the bands add back up exactly.
An effect with its own delay (oversampling, for example) or several modules chained in one loop can make the sum sound slightly thinner around FREQ.
If you notice it, nudge FREQ or use LR2.

For the full two-piece-band bass setup, patch the high send to a pitch shifter set one octave up, then to *Monolith*, and back to the high return.

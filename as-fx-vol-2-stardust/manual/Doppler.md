*Doppler* is a rotating speaker cabinet, the swirling sound of the classic organ setup.
A spinning horn plays the highs and a spinning drum plays the lows.
Switch between slow and fast and hear them speed up and slow down at their own pace.

- **MODE**: **B**rake stops the rotors, **S**low gives the gentle chorale swirl, **F**ast the fast tremolo. Click the position you want.
- **SPEED** (**H** and **D**): how fast the horn and the drum spin, each on its own. Center is the classic speed of a real cabinet; turn left to slow the rotor down, right to speed it up. The knob works on the speed selected by the switch: on Slow it goes from very slow to a quicker swirl, on Fast from a gentle tremolo to a very fast one. The tooltip shows the speed as a percentage of the classic one. They have no effect on Brake.
- **ACCEL**: how long the rotors take to change speed, from almost instant to about 5 seconds for the drum. The horn always spins faster than the drum, as in a real cabinet. Slowing down and braking take a little longer than speeding up.
- **DRIVE**: tube preamp before the cabinet. At 0 the sound is clean; turn it up for a warm growl. Like a real tube preamp, it gets a little louder as you turn it up.
- **BALANCE**: horn against drum. Turn left for more drum (lows), right for more horn (highs). Center plays both at full level.
- **SPREAD**: width of the two virtual microphones. At 0 the sound is mono; turn it up for a wide stereo swirl.
- **TONE**: cabinet tone. **W**arm for a softer horn, **B**right for a more cutting one.

The two LEDs at the top show the rotors: **H** (yellow) for the horn, **D** (red) for the drum.
Each one pulses once per turn, so you can see them speed up, slow down and stop.

##### Inputs and outputs

ACCEL, BALANCE, DRIVE and SPREAD have CV inputs.
Each voltage adds to its control.
0V to 10V covers the whole range (BALANCE: -5V to +5V).

The MODE CV input works like a footswitch.
While the gate is HIGH, the speed flips: Slow becomes Fast, Fast becomes Slow and Brake becomes Fast.
The lever moves to show it, and goes back when the gate goes LOW.

You can still move the switch by hand while a cable is patched.
If you move it while the gate is HIGH, the lever keeps your new position when the gate goes LOW.
From then on, a HIGH gate selects the opposite speed from before (for example, gate HIGH = Slow instead of Fast), until you set the switch back.

The cabinet has one speaker, so a stereo signal at the **L** and **R** inputs is mixed to mono first.
With only L connected, it plays that signal.
The **L** and **R** outputs on the right are the stereo output from the two microphones.

##### Clock and Reset

Patch a clock into **CLOCK** and the rotors lock to its tempo.
Slow and Fast each move to the nearest number of turns per clock pulse (from 1 turn every 4 pulses up to 8 turns per pulse), so the swirl pulses in time with the music.
The horn and the drum always end up at different speeds, so they keep their typical beating.
Turning the H or D SPEED knob moves its rotor to the next division in steps.
Changing speed still takes the ACCEL time; the rotors lock to the beat once they reach their new speed.
Brake works as always.
If the clock stops, *Doppler* keeps the last tempo.

A trigger at **RESET** quickly turns both rotors to face the front, and the next clock pulse counts as the first beat.

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.
While bypassed, *Doppler* keeps counting the clock, so it comes back in time.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.

- **Chorale**: the classic organ sound on Slow, lightly driven.
- **Tremolo**: the same sound on Fast.
- **Gospel Growl**: Fast with heavy drive and a slow spin-up, for driving organ parts.
- **Guitar Rotor**: more drum, brighter cabinet and a slightly faster drum, for guitar.
- **Slow Spin Pad**: very slow rotors, the slowest spin-up and full stereo width, for pads and ambient sounds.
- **Mono Cabinet**: one microphone position, for mono mixes.

#### Starter tips

Patch a sustain pedal or a gate into the MODE CV input and switch between Slow and Fast like an organ player.

Try Brake at the end of a phrase: the rotors coast to a stop.

ACCEL at its maximum makes every speed change part of the performance.

With a clock patched, the H and D SPEED knobs choose which divisions Slow and Fast land on: turn them to move to the next division.

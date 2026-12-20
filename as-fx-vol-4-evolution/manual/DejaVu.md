*Déjà Vu* is a stereo freeze effect: it catches a moment of your sound and holds it forever, so you can play on top of it.
Stack up to four frozen layers, shift each one in pitch to build chords, and let it freeze by itself on every new note.

It has two engines, set from the right-click menu.
*Granular* (the default) rebuilds the sound from tiny overlapping pieces, with a grainier, more retro character.
*Spectral* gives a smooth, bright and endless sustain.

##### How it works

*Déjà Vu* is always listening.
When you press **FREEZE**, it keeps the last moment you played (as long as **CAPTURE**) and turns it into an endless sound: a *layer*.
The layer fades in over **ATTACK** and, when you let it go, fades out over **RELEASE**.
Your dry signal keeps passing through, and **BLEND** sets the balance between the two.

##### Controls

- **CAPTURE**: how much of your sound each freeze takes, from 50 milliseconds to 2 seconds. Short captures hold one note; long ones hold a whole chord or phrase, with its movement.
- **BLEND**: the balance between your dry signal and the frozen sound. From fully left to the center, the frozen sound comes up while the dry stays at full level. From the center to fully right, the dry goes down: at 100% you only hear the frozen sound.
- **SIZE**: changes the texture. In Spectral it smears the sound: low values keep it clear and close to the original, high values wash it into a soft cloud. In Granular it sets the length of the pieces, from 20 to 500 milliseconds: short pieces sound buzzy and grainy, long ones smooth. The volume stays the same as you turn it.
- **PITCH**: the pitch of the next layer, from -24 to +24 semitones, in semitone steps. It never moves a layer that is already sounding: freeze, move PITCH, freeze again, and you have a chord.
- **ATTACK**: how long a new layer takes to fade in, from 5 milliseconds to 10 seconds.
- **RELEASE**: how long a layer takes to fade out when you let it go, from 5 milliseconds to 10 seconds.
- **DIVE** (next to RELEASE): when on (LED lit), a layer drops in pitch while it fades out with RELEASE, like a tape slowing to a stop. A long RELEASE gives a slow dive, a short one a quick drop. The depth (one or two octaves) is set in the menu.
- **RND INT**: switches the random interval on and off (LED lit when on). Each new layer adds a note of a chord to PITCH; the chord is set in the right-click menu (see Settings).
- **GLIDE**: with GLIDE above zero, a new layer slides to the PITCH setting, in up to 2 seconds. At zero it starts directly at the new pitch.
- **FROM**: where GLIDE starts. **P** (default): from the pitch you played. **L**: from the pitch of the layer that was sounding before, so each new layer moves on from the last one, like a melody.
- **DRIFT**: how much the frozen sound moves. At low values it stays steady, like a held note. Higher values make it shimmer and wander, more alive and less like a loop.
- **LAYERS**: how many layers can sound at the same time, from 1 to 4. When they are all in use, a new freeze lets the oldest one go (it fades out with RELEASE).
- **TONE**: the color of the frozen sound only; your dry signal is not touched. At the center it is unchanged. Turn it left to make it darker and more distant, right to make it thinner and airier. It is a good way to keep stacked layers from getting muddy.
- **LEVEL**: the output level, from silence to +6 dB, with 0 dB at the center.
- **MODE** (**A** / **M** / **L**): how **FREEZE** works.
	- **A** (*Auto*): press FREEZE to arm it (the pad stays lit). From then on, every new note you play freezes by itself and adds a layer. Press again to disarm and let all layers go.
	- **M** (*Momentary*): the sound stays frozen while you hold FREEZE, and fades out with RELEASE when you let go. Like a sustain pedal.
	- **L** (*Latch*): each press freezes a new layer, which keeps sounding until you press **CLEAR** (or until it is pushed out by a newer layer). With LAYERS at 1, FREEZE works as an on/off switch: press to freeze, press again to let go.
- **FREEZE**: freezes, as set by MODE. It lights while frozen (Latch), held (Momentary) or armed (Auto). It blinks briefly each time a layer is added: in Latch, when a press adds one to the layers already sounding; in Auto, each time a note freezes.
- **CLEAR**: lets all the layers go at once, in any mode. In Auto, the module stays armed. Changing MODE also lets all the layers go. Lowering LAYERS does not: the extra layers leave one by one, oldest first, with the next freezes. BYPASS does not either: the layers stay frozen and sound again when you turn the effect back on.
- **TRAILS**: changes how CLEAR lets go. Off (LED off), the layers stop quickly. On (LED lit), they fade out over 4 seconds (2 or 8 seconds in the menu).
- **DIVE** (next to TRAILS): when on, the layers that CLEAR lets go with TRAILS drop in pitch while they fade out. It is separate from the DIVE next to RELEASE, so you can use one without the other. With TRAILS off, CLEAR stops the layers without a dive. The depth is set in the menu.
- **AUTO SENSE**: how loud a note has to be for Auto to freeze it. Turn it up to catch soft notes, down so only strong attacks freeze. The tooltip shows the threshold, from -12 dB to -60 dB.

The LED at the top lights while a layer is frozen.

##### Inputs and outputs

- **FREEZE** CV: works like the pad. In Momentary, the sound stays frozen while the gate is HIGH. In Latch, each trigger freezes a new layer. In Auto, each trigger arms or disarms.
- **CLEAR** CV: a trigger lets all the layers go, like the pad.
- **PITCH** CV: adds to the PITCH knob at 1V/octave, for the next layer. Use a sequencer or a keyboard to choose the pitch of each layer.
- **SIZE**, **ATTACK**, **RELEASE**, **DRIFT**, **TONE** and **BLEND** CV: add to their knobs; 10V covers the whole range. ATTACK and RELEASE CV act at once on every layer that is fading in or out.
- **FX SND** (**L** and **R**, left side): the frozen sound alone, after TONE and before BLEND and LEVEL.
- **FX RTN** (**L** and **R**, right side): when something is connected, what comes back replaces the frozen sound before BLEND and LEVEL. With only L connected, both channels get it. With nothing connected, the frozen sound goes straight on.
- The **L** and **R** inputs (marked **I**) take your signal. With only L connected, both channels get your mono signal.
- The **L** and **R** outputs (marked **O**) are the stereo output.

FX SND and FX RTN are an effects loop for the frozen sound only: patch a reverb, a delay or a filter there, and your dry signal stays clean.
The tail of that effect keeps ringing after CLEAR or RELEASE, until it dies out on its own.

##### Bypass

Press the **BYPASS** pad to bypass the effect; it stays lit while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time.
While bypassed with the pad, *Déjà Vu* keeps listening: you can freeze (or Auto can freeze) and hear the layers when you turn the effect back on.

##### Settings

Right-click the panel to set:

- **"Engine"**: **Granular** (default) or **Spectral**. Switching fades between the two, and the layers keep sounding.
- **"Granular reads"** (Granular engine only): where in the capture the pieces come from.
	- **Loudest part of the capture** (default): the loudest moment of what was captured. You always freeze the note, not the silence after it, and the level stays even.
	- **End of the capture**: the last thing you played when you pressed FREEZE. It follows your playing more closely, which gives more nuance live, but if you freeze during a pause or the end of a note, the frozen sound comes out quieter.
- **"Dry signal at the output"**: on by default. Turn it off to hear only the frozen sound, for example when *Déjà Vu* sits in a send.
- **"CLEAR fade with TRAILS"**: how long CLEAR takes to let the layers go when TRAILS is on: **Short** (2 seconds), **Mid** (4 seconds, default) or **Long** (8 seconds).

Under **"Pitch of new layers"**:

- **"Freeze adds"**: **One layer** (default) or **Two layers**: each freeze adds the sound at the pitch you played plus a copy at PITCH, so one press gives you an interval (set PITCH to +7 for a fifth, +12 for an octave). The two come and go together and count as one layer for LAYERS.
- **"Random interval (RND INT)"**: **Major triad** (default) or **Minor triad**, used while RND INT is on. Each new layer adds a note of the chord (root, third, fifth or octave) to PITCH: the first one takes the root and each next one moves at random to the chord note just above or below, so the line never jumps more than a fifth. CLEAR starts it again from the root. In Auto it builds chords by itself.
- **"Detune per layer"**: **Off** (default), **Subtle** or **Wide**. Each new layer is slightly out of tune with the others: Subtle thickens the sound like a chorus, Wide sounds clearly detuned and lo-fi.
- **"Dive on release (DIVE)"**: **-1 octave** (default) or **-2 octaves**, used while the DIVE next to RELEASE is on.
- **"Dive on clear (DIVE by TRAILS)"**: **-1 octave** (default) or **-2 octaves**, used while the DIVE next to TRAILS is on.

Under **"Auto"**:

- **"Ignore onsets quieter than the frozen layer"**: off by default. When on, Auto skips a note that is clearly quieter than the layer already frozen. Use it with a delay in front of *Déjà Vu*: otherwise each repeat freezes as a new, quieter layer, and the frozen sound slowly fades away.

##### Notes

With BLEND at 100%, the frozen sound is about as loud as the moment it captured.
The frozen sound is gently limited, so stacking four layers never gets out of hand.

In Spectral, a new layer starts a few milliseconds after you press FREEZE (the time it takes to analyze the sound), then fades in with ATTACK.

Auto listens for the start of each note.
It freezes a moment after the attack plus the CAPTURE time, so the layer holds the sustained note and not the pick or the hit.
Notes played legato (slides, soft hammer-ons, a note changing without a new attack) are not detected.
With very rhythmic playing, layers come and go all the time: raise CAPTURE or lower LAYERS to calm it down.

If you freeze very quickly many times in a row with a long RELEASE, the oldest fading layers are cut short to make room for the new one.

In a loop of *Ouroboros*, turning that loop off silences *Déjà Vu* at once, even when *Ouroboros* is set to **Tails**: a frozen sound never dies out by itself.

##### Factory presets

The presets are examples of typical uses and starting points, not finished settings.
How they sound depends on your material and its level, so adjust them to fit your patch.

- **Endless Pad**: one long, smooth layer under your playing. Press FREEZE on a chord, play on top, press again to let go.
- **Chord Builder**: up to four layers that fade in slowly. Freeze a note, move PITCH (or play another note), freeze again to build a chord. CLEAR lets it all go gently.
- **Auto Swells**: Auto mode for guitar or keys. Arm it, and every new note swells in behind you, two layers at a time.
- **Sustain Pedal**: Momentary mode. Hold FREEZE (or send a gate) to sustain what you just played, like a piano's sustain pedal.
- **Octave Halo**: a layer an octave up that glides into place and shimmers, for a bright halo over your playing.
- **Sub Floor**: a dark layer an octave down, a steady foundation for drones and ambient pieces.
- **Grain Cloud**: the Granular engine with long captures and a lot of DRIFT, a moving cloud of pieces of your sound.
- **Tape Glitch Hold**: the Granular engine reading the end of the capture with short pieces, in Momentary mode. Tap FREEZE for stuttering, tape-like holds.
- **Chord Walk**: Auto with RND INT on. Arm it and play single notes: each one freezes a note of a major triad, moving to the next chord note up or down, up to four layers. CLEAR starts again from the root.
- **Falling Layers**: Latch with both DIVE buttons on. Each layer drops an octave when a newer one pushes it out; CLEAR lets them all fall two octaves over 8 seconds, like a tape slowing down.
- **Glide Melody**: Latch with FROM on **L**, a long GLIDE and RND INT on a minor triad. Each new layer slides from the last one, so the frozen sound moves like a slow melody.
- **Echo Catcher**: Auto for a delay placed in front of *Déjà Vu*. AUTO SENSE is lower and "Ignore onsets quieter than the frozen layer" is on, so only the notes you play freeze, not their repeats.

#### Starter tips

Start in Latch with LAYERS at 1: press FREEZE on a chord, play over it, press again to let go.

To build a chord, raise LAYERS, freeze a note, change PITCH and freeze again.

If the layers get muddy, turn TONE a little to the right; if they are too bright, turn it left.

Long ATTACK and RELEASE times make the frozen sound swell in and out like strings or a pad.

#### Expert tips

Patch a sequencer to the PITCH CV and a clock to the FREEZE CV in Latch: each step freezes a new layer at a new pitch, building an evolving chord.

Patch a reverb into the FX loop: the reverb only gets the frozen sound, so your dry playing stays clear, while the frozen layers turn into a huge ambient wash.
Try *Rainfall* or *Vapour*.

Send a slow LFO to the DRIFT or TONE CV for a frozen sound that keeps changing.

In Auto with LAYERS at 1, every note replaces the last one: the frozen sound follows your playing, always one note behind.

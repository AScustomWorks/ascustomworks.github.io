*Ouroboros* is a stereo effects loop switcher, like the pedalboard switcher of a guitar rig.
Patch up to ten effects into its loops, then decide which ones are on and in which order, and save it all as one of 16 scenes, including the settings of each effect.

##### Loops

Each loop has a send and a return, left and right:

- The **S** column (send) goes to the input of your effect.
- The **R** column (return) comes back from the output of your effect.
- The loops are in five rows of two: odd loops (01, 03, 05...) on the left, even loops (02, 04, 06...) on the right. A red line links each loop number to its **LOOP BYPASS** jack (see Automation).
- In each loop the **L** jacks are on top and the **R** jacks below.

The send sits on the side where your effect's input is, and the return on the side of its output, so the cables don't cross.

For a mono effect, patch only the **L** send and the **L** return: the return feeds both channels.
A loop with only its send patched passes your signal on unchanged, so a send can also feed a tuner or a scope.

Your signal comes in at **IN** and leaves at **OUT**.
With only **IN L** connected, both channels get your mono signal.

##### The screen

- **SCENE**: the scene that's playing. A red asterisk means the scene has changes you haven't saved yet.
- The list at the top names each loop after the module patched to it, or "LOOP N" when nothing is patched. A red dot marks a loop that's patched but turned off. Each loop number sits in a small box with the colors of its block.
- **CHAIN ORDER**: your signal goes from **IN** through the blocks to **OUT**, following the line: left to right on the top row (positions 1 to 3), then the middle row (4 to 7), then the bottom row (8 to 10). Each block shows the loop number. AS FX modules show their own panel colors.
- Click the **BYPASS** tab under a block to turn that loop on or off. A red tab means the loop is off, and your signal skips it.
To change several loops at once, press a tab and drag across the others: they all take the state of the first one.
- Drag a block to another position to change the order (Edit mode only).
- **MODE** shows **EDIT** or **LIVE**. Next to it, **ACTION** shows **SAVE TO NN**, **SAVE ON THIS SCENE** or **SAVED TO SCENE NN** when it applies (see below).
- The line above them shows **RECOVERED**, **SCENE RESET** or a MIDI warning when it applies.

Loops without cables are drawn dimmed.

##### Scenes

A scene stores:

- the order of the ten loops,
- which loops are on and which are off,
- the settings of the module patched to each loop.

Turn **SCENE** to pick one of the 16 scenes, or press **NEXT** or **PREV** to go to the next or the previous one (after 16 comes 1, and before 1 comes 16).
When the scene changes, the order and the loops change at once, with short fades so there are no clicks, and each effect gets the settings saved in that scene.

##### Edit and Live

*Ouroboros* starts in *Edit mode*: what you change on the screen is a change to the scene, and you decide whether to keep it with **SAVE** or drop it with **REVERT**.

Press **EDIT/LIVE** to switch to *Live mode*; the pad lights green and the screen shows **LIVE**.
In Live mode you can only turn loops on and off, and those changes are temporary: they are dropped when the scene changes or when you go back to Edit mode.
The order can't be changed in Live mode.

##### Save and Revert

**SAVE** stores the scene as it sounds now, including the current settings of the effects in each loop.
The screen confirms it in green with **SAVED TO SCENE NN** for a couple of seconds.
Turning effect knobs doesn't mark the scene as changed: press SAVE to keep them.

When the scene has unsaved changes (red asterisk), **SCENE**, **NEXT** and **PREV** don't change the scene: they pick where to save it, and the screen shows **SAVE TO NN**.
Press SAVE to store the changes there; the original scene stays as it was.
Press **REVERT** to drop the changes and go to the scene shown.

REVERT also brings the effects back to their saved settings, and in Live mode it clears the temporary on/off changes.

To save to another scene without changing anything on the screen first, for example after adjusting only the effect knobs, hold **Shift** and click **SAVE**.
SAVE lights green and the screen shows **SAVE ON THIS SCENE**.
Turn **SCENE** or press **NEXT** or **PREV** to pick another scene (**SAVE TO NN**): the effects keep your current settings while you choose.
Press SAVE again to store everything there, or REVERT to cancel.

Pressing **SAVE** in Live mode, after turning some loops on or off, works the same way: the green light means the Live changes are waiting for a second SAVE, and you can pick another scene before you press it.
Your original scene is never overwritten until you press SAVE the second time.

Press the red **RESET SCENE** button to start the scene from scratch: the order goes back to 01 to 10 and all loops turn off, and the screen shows **SCENE RESET** for a moment.
It's a change like any other: press SAVE to keep it or REVERT to undo it.
The effect settings saved in the scene are not touched until you press SAVE.
RESET SCENE works only in Edit mode, so it can't switch off your chain by accident on stage.

If you save the patch with unsaved changes, they come back when you open it, and the screen shows **RECOVERED**: press SAVE to keep them or REVERT to drop them.

##### Effect settings

*Ouroboros* remembers the settings of the effect patched to each loop by its position.
When a scene is recalled, a loop's settings are applied only if the same model of module is still patched to that loop.
If you move an effect to another loop, or replace it with a different module, that loop's saved settings are ignored until you save the scene again.

- The module of a loop is the one patched to its **L** send. If nothing is patched there, *Ouroboros* checks the **R** send, then the returns.
- Only knobs, switches and buttons are recalled; things a module stores in other ways (a sequence, a loaded sample, menu options) are not.
- The **BYPASS** pad of AS FX modules is never saved in a scene: the loop on/off of *Ouroboros* takes its place. For modules of other brands, their bypass control is recalled like any other control.
- Settings jump to their new values: a delay time that changes while the echoes ring may bend their pitch.
- If a knob is MIDI-mapped or moved by another module, it and the scene both try to set it, and the last one wins.

Opening a patch never changes the effects: they open with the settings saved in the patch.
Loading a preset of *Ouroboros* with the patch open applies the current scene's settings to the effects right away.

##### Automation

You can change scenes from other modules:

- **SCENE CV** (the jack below the SCENE knob): 0V to 10V picks the scene, in 16 steps of 0.625V. The voltage adds to the knob, wrapping around after 16. A sequencer of voltages picks scenes directly.
- **NEXT CV** (below the NEXT pad): each trigger goes to the next scene, just like pressing NEXT.
- **PREV CV** (below the PREV pad): each trigger goes to the previous scene, just like pressing PREV.
- **LOOP BYPASS** (the column of jacks between the loops): each trigger turns its loop on or off, like clicking its **BYPASS** tab. It works in Edit and Live mode.
- Right-click the **SCENE** knob or the **NEXT** or **PREV** pad to map them to a MIDI controller.

Changes happen the moment the voltage or trigger arrives: if your sequencer plays in time, the scene changes play in time.
To change scenes only on the bar, divide your clock before it reaches NEXT CV, PREV CV or your sequencer.
Modules like those in AS-Seqs-n-Tools let you build any automation you need.

The changes made with **LOOP BYPASS** are temporary, like the Live mode changes: they are dropped when the scene changes, with REVERT and with RESET SCENE, but not when you switch between Edit and Live.
To keep them in the scene, press SAVE: the light turns green and the screen shows **SAVE ON THIS SCENE**; press SAVE again to store the scene as it sounds, or pick another scene first.
If the scene already has unsaved changes in Edit mode, a single SAVE stores it as it sounds, **LOOP BYPASS** changes included.
A sequencer patched to the **LOOP BYPASS** jacks can mute and unmute effects in time, like the mutes of a mixer.

While the scene has unsaved changes (red asterisk or green SAVE light), the SCENE CV is ignored, so a sequencer can't move the save destination.
It works again after SAVE or REVERT.

To sync your effects to a tempo, patch the clock straight to each of them: in Rack, one output can feed many cables.

##### MIDI control

*Ouroboros* has its own MIDI input, so a MIDI footswitch or controller can change scenes and switch effects without other modules or cables.

Right-click the panel and open **"MIDI"**:

1. Pick the driver, the device and the channel (**"Omni"** listens to all channels).
2. Open a function (Next scene, Previous scene, Bypass, Revert or Loop 1 to Loop 10), choose **"Learn"** and press the pedal or pad you want. The menu then shows its note or CC. **"Clear"** removes it.

- **Next scene**, **Previous scene**, **Bypass** and **Revert** work just like their pads.
- **Loop 1** to **Loop 10** turn their loop on or off, like a trigger at its **LOOP BYPASS** jack: the change is temporary until you SAVE it (see Automation).
- **Program Change** messages 0 to 15 pick scenes 1 to 16, the way most MIDI pedalboards change presets. Turn off **"Program Change selects scene"** in the same menu if your controller sends them for something else. Higher program numbers are ignored.

A Program Change moves the **SCENE** knob like NEXT does: with unsaved changes it picks where to save, and with a cable in **SCENE CV** it holds only until the voltage moves to another step.

A note or CC can drive only one function: learning it for a new function takes it away from the old one.
The press you use to learn doesn't do anything else.

For a CC, choose the kind of pedal in **"CC pedal"**:

- **"Momentary"** (default): for a switch that sends a high value while pressed and a low value when released.
- **"Latching"**: for a pedal that sends a high value on one press and a low value on the next. Each press is a tap.

The menu also checks whether another module listens to the same note or CC on the same device and channel: *Ensō*, *Ouroboros* and VCV's **MIDI-Map**, **MIDI-CC** and **MIDI-Gate**.
The function then shows **"!"** next to its note or CC, and its submenu lists the other modules under **"Also used by"**.
Right after a Learn, the screen also shows **"CC 20 ALSO IN USE"** for a moment.
The note or CC is assigned anyway, in case you want one pedal to do both things.
Modules from other brands can't be checked.

The MIDI setup is saved with your patch and with your own presets.
**"Initialize"** keeps it.

##### Bypass

Press the **BYPASS** pad to bypass *Ouroboros*: all the loops are skipped and **OUT** gets your dry signal.
The pad stays lit red while bypassed.
A trigger at its CV input does the same.
The change fades smoothly, so there are no clicks.

Unlike Rack's own bypass (right-click > Bypass), which switches at once and can click, it switches with a smooth transition.
And because it follows CV, a sequencer, a clock or a footswitch can switch it exactly on time, without stopping your patch or your sequence to click.

##### Settings

Right-click the panel to set:

- **"Loop off"**: what happens to the sound of an effect when you turn its loop off. **Tails** (default) lets the echoes and reverb tails ring out. **Cut** stops them at once.
- **"MIDI"**: see "MIDI control".
- **"Copy scene NN to"**: copies the current scene, as saved, to another scene, including the effect settings. It's not available while the scene has unsaved changes (use SAVE TO NN instead).

##### Notes

- **NEXT** and **PREV** move the **SCENE** knob, but Rack's undo doesn't record it, so you can't undo a NEXT or PREV press. If you undo a move of the SCENE knob made by hand before using NEXT or PREV, the knob goes back to where it was before that move, and the NEXT and PREV presses are lost.
- If the **SCENE** knob is mapped to a MIDI controller with absolute positions, pressing NEXT or PREV makes the knob and the controller disagree until you move the controller again.
- With **Tails**, a loop that is off keeps playing its tail until it goes quiet for a second, or for up to 30 seconds, so a self-oscillating effect doesn't ring forever.
- A loop with *Ensō* or *Déjà Vu* always works as **Cut**: a loop or a frozen sound never dies out by itself, so turning the loop off silences it at once.
- Each loop adds a tiny, fixed delay. *Ouroboros* keeps it the same whether a loop is on or off, so turning loops on and off never shifts your timing or colors your sound.

#### Starter tips

There are no factory presets: scenes depend on your effects.
Here are some ideas, using a simple loop plan such as 1 dynamics, 2 drive, 3 modulation, 4 delay, 5 reverb:

- **Build-up**: scene 1 with one loop on, scene 2 with two, and so on. Press NEXT for a crescendo.
- **Audition**: one loop on per scene, to hear each effect alone.
- **Song**: intro, verse, chorus, solo, bridge and outro, each with its own combination and effect settings.
- **Order lab**: the same effects in different orders, such as fuzz before or after the modulation, or delay before or after the reverb, to compare them by ear.

Save your bank of 16 scenes as a preset of *Ouroboros* (right-click, **"Preset"**, **"Save as"**), and it will bring back your effect settings too, wherever the same models are patched to the same loops.

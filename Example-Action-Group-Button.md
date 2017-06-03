This example will walk through the config file for MAS_pb_AG1, a push-button style toggle for action group 1.  The full config file is in MOARdV/MAS_ASET/Push_Button_Module/MAS_pb_AG1.cfg.  The reader should already be familiar with prop config files, so this example focuses on the MAS configuration.

```
MODULE
{
  name = MASComponent
```
The prop module for anything that is not a monitor is [[MASComponent]].

### Collider
```
  COLLIDER_EVENT
  {
    name = Collider
```
The first thing we plug into this [[MASComponent]] is a COLLIDER_EVENT.  This is the node that handles button clicks, and thus makes the IVA experience interactive.  Without the COLLIDER_EVENT, all we'd have is a bunch of data displays and decorations.  This prop unimaginatively names the COLLIDER_EVENT "Collider".  The name is only important when an error occurs: If there is a problem with the COLLIDER_EVENT, the log will name the node that failed to configure, along with the name of the prop it's attached to.

```
    collider = pb_Collider
    onClick = fc.ToggleActionGroup(1)
    sound = ASET/ASET_Props/Sounds/pb_Push02
    volume = 1
  }
```
Here is the core of a COLLIDER_EVENT.  It contains the `collider` parameter, which tells MAS the name of the collider that this event cares about.  It also includes the name of a sound effect to play, and the volume that sound should be played at.

The `onClick` parameter makes the collider do something other than play sound effects.  In this case, it is the action `fc.ToggleActionGroup(1)`.  All MAS-native actions are prefixed by `fc.`, which means "Flight Computer".  MAS actions that are related to mods that MAS supports will have different prefixes, such as `mechjeb.` or `realchute.`.  If we refer back to the home page of the wiki, we can see that the `fc` group's methods are described on the [[MASFlightComputerProxy]] page, and the explanation for `ToggleActionGroup(1)` is [here](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#fctoggleactiongroupdouble-groupid).

We can see that the `onClick` parameter will toggle Action Group 1 from off to on (or on to off) when it is called.  So, the COLLIDER_EVENT does the actual work of toggle Action Group 1.

### Animation
```
  ANIMATION_PLAYER
  {
      name = Button press animation
      animation = pb_PushAnim
      animationSpeed = 1.0
```
Next up is the ANIMATION_PLAYER node.  An Animation Player plays an animation from beginning to end, or from end to beginning, depending on the state of a variable.  When the variable transitions from false to true, the animation is played forwards.  When the variable transitions from true to false, the animations is played in reverse.

In this example, the ANIMATION_PLAYER node is named "Button press animation".  MAS will find the animation named "pb_PushAnim" in the prop, and it will play that animation at a speed of 1.0, or 100% of the speed stored in the prop.

```
    variable = fc.GetActionGroup(1)
  }
```
The variable that controls the animation is `fc.GetActionGroup(1)`.  Referring to the [[MASFlightComputerProxy]] documentation, we see that this method returns the 1 if the selection action group is "on", and 0 if it is "off".  Since there is no `range` field in this node, the variable operates in Boolean Mode, as opposed to Threshold Mode.  Boolean mode is the preferred configuration for variables, since the only thing that a node does when it receives an update is determine if the variable is greater than 0 or not.  Any positive value is treated as "true", while any negative value is treated as "false".

Threshold Mode works in a similar way, but it tests to see if a variable falls between the two ends of a specified range.  Threshold Mode is useful when there's a range of valid values to worry about.

### Text
The contents of the text node are rearranged in this example to group similar components together for easier explanation.
```
  TEXT_LABEL
  {
    name = Top Legend
    transform = Legend_Upper
```
Here, we see the TEXT_LABEL node is named `Top Legend`, and the transform in the model where this text will be attached is named `Legend_Upper`.
```
    font = Arial Bold
    fontSize = 3.9
    lineSpacing  = 0.9
    alignment = Center
    anchor = MiddleCenter
```    
These entries in the config file tell MAS, in part, how to display the text in question.  The prop wants to use the Arial Bold typeface, with a size of 3.9.  The ASET Props modular push button documentation provides guidelines on sizes to use, but it's a good idea to see how those sizes look for a particular application.

MAS includes a few [[Fonts]] for text, and it can load any OS font installed on the player's computer.  If a requested font can not be found, MAS will fall back to using the Liberation Sans regular font, which is typographically similar to Arial.

At present, MAS does not use TMPro.  It has its own text renderer that predates the KSP migration to TMPro.

The line spacing of 0.9 means that multi-line text will have a slightly smaller row-to-row spacing than what the typeface says it should use.  The text is center justified (`alignment = Center`), and the anchor point for the text is the middle (vertically) center (horizontally) of the text.  There are a variety of options for the anchor, as explained in the entry for [TEXT_LABEL](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent#text_label).
```
    emissive = active
    activeColor = COLOR_MOARdV_ActiveBacklightText
    passiveColor = COLOR_MOARdV_UnlitText
```
The `emissive` field controls whether the displayed text has an emissive color or a diffuse color.  Emissive text "glows", allowing it to be read when there is little ambient light.  In this case, the emissive field is set to `active`, which means that the text is emissive any time the controlling variable is greater than minimum value of its range.

The passive color, which is used when the text is not emissive, is the color assigned to COLOR_MOARdV_ActiveBacklightText.  This color is a named color defined in a config file (in this case, in MOARdV/Props/MAS_ColorTable.cfg).  The advantage of named colors is two-fold: first, it allows props to use a common palette of colors.  If the prop author wants to change those colors, only one entry in one file has to change.  Second, each command pod config file can override global colors in [[MASFlightComputer]], so if an IVA maker wants to use existing props, but wants different colors, all the IVA maker has to do is add overrides to the command pod's config file.


-- STILL WORKING ON THIS PAGE --

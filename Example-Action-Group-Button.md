This example will walk through the config file for MAS_pb_AG1, a push-button style toggle for action group 1.  The full config file is in MOARdV/MAS_ASET/Push_Button_Module/MAS_pb_AG1.cfg.  The reader should already be familiar with prop config files, so this example focuses on the MAS configuration.

```
MODULE
{
  name = MASComponent
```
The prop module for anything that is not a monitor is [[MASComponent]].

```
  COLLIDER_EVENT
  {
    name = Collider
```
The first thing we plug into this [[MASComponent]] is a COLLIDER_EVENT.  This is the node that handle button clicks, and thus makes the IVA experience interactive.  Without the COLLIDER_EVENT, all we'd have is a bunch of data displays and decorations.  This prop unimaginatively names the COLLIDER_EVENT "Collider".  The name is only important when an error occurs: If there is a problem with the COLLIDER_EVENT, the log will name the node that failed to configure, along with the name of the prop it's attached to.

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

-- STILL WORKING ON THIS PAGE --

## Current Release

### MAS v0.95.0
For KSP 1.6.0-1.6.1, 18 February 2019.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.
* Requires MechJeb 2.8.2 or later to interface with MJ.

#### ATTENTION PROP MAKERS
* `fc.SetHeading(reference, heading, pitch, roll)` was removed.  Please use `fc.EngageAttitudePilot(reference, heading, pitch, roll)`.

#### Fixes
* MAS v0.95.0 is compatible with MechJeb 2.8.2.

#### New Features
* `fc.FormatString(format, arg0)` formats a single argument using C# string formatting.  This allows the format string to be a variable.
* `fc.EngageAttitudePilot(reference, heading, pitch)` allows the vessel heading to be fixed towards an off-axis direction without locking roll.
* The MAS attitude control system now has an "UP" reference option for controlling vessel orientation.
* IndicatorADV props have been upgraded for MAS thanks to alexustas.  All current Indicator ADV props have been updated.
* IFMS integrated flight management system has been updated again.

## Under Development

### MAS v0.95.1
For KSP 1.6.0-1.6.1, unreleased.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### ATTENTION IVA MAKERS
* The MAS_IndADV_2Scales props have been removed to make way for modernized versions of the props.
* The MASContextMenu part module is deprecated.  It will be removed in v0.96.0.
* `fc.TogglePersistent(persistentName)` no longer returns a string in the corner case where `persistentName` was a string that could not be converted to a number.  In those cases, the persistent is treated like it was 0, and it allows for more efficient evaluation of `TogglePersistent`.

#### Fixes

#### New Features
* The [ANIMATION_PLAYER](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent#animation_player) now supports looped animations and variable animation speeds.
* `fc.ColorTag(colorName)` returns the [Color Tag](https://github.com/MOARdV/AvionicsSystems/wiki/Formatted-Rich-Text#color-tags-rrggbbaa) that corresponds to the selected named color.  Issue #251.
* Similarly, `fc.ColorComponent(colorName, channel)` will return the R, G, B, or A value for the named color identified by `colorName`.  Issue #251.
* The Mk1 Command Pod [Operations Manual](https://github.com/MOARdV/AvionicsSystems/wiki/Operations-Manual-Mk1) is now available.
* MiniAVC is no longer packaged with MAS.

## Earlier Releases

* [Releases for KSP 1.6.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.6.x)
* [Releases for KSP 1.5.x and earlier](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.5.x-and-older)

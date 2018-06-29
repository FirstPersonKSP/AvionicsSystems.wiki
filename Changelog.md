## Current Release

### MAS v0.19.0
For KSP 1.4.0 - KSP 1.4.4, 20 JUN 2018.

#### Known Issues
* MAS supports localization in the KSP GUI!  If you are able to provide translations, please take a look at [the localization file](https://github.com/MOARdV/AvionicsSystems/blob/master/GameData/MOARdV/AvionicsSystems/Localization/en-us.cfg).  Currently supported languages are *en-us*.
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KSP 1.4.4 has a bug where aero effects (re-entry flames) can appear inside the IVA.  When these effects are active, colliders (buttons) inside the effects are not clickable.  This is a stock bug.

#### ATTENTION Players
* MAS uses its own maneuver planner (accessible from the MFD2 PLAN page) as well as its own Maneuver Autopilot (accessible from the MFD2 PLAN and MFD2 MNVR pages).  These may be buggy, but I would like feedback on both.  If you prefer using MechJeb to plan or to execute maneuvers, it is still accessible from the MechJeb control panel in the lower-central portion of the MRK-DM IVA.
* MFD2 (the modern MAS MFD design) now has an [operations guide](https://github.com/MOARdV/AvionicsSystems/wiki/MFD2-Operations-Guide) on the wiki.  This is still a work-in-progress.

#### ATTENTION IVA Prop Makers
* The `fc.Rcs` family of functions has changed as well.  Instead of returning RCS fuel in terms of mass, it returns RCS fuel in terms of units, like the generic resource queries.  There is now a `fc.RcsDensity()` function that can be used to query the current density of remaining propellant, and a `fc.RcsMass()` to query the current mass.
* The ASET Crew Manuals now have MAS equivalents.  The MAS versions of these props use the same name as the original ASET prop, with "MAS_" prefixed to the name.
* The ASET Advanced RCS control has been ported to MAS.
* A few other props have been added to MAS.

#### Fixes
* Misplaced / wrong-sized celestial bodies in MASCamera views have been fixed.  Issue #177.

#### New Features
* `fc.HeadingRate()` reports the instantaneous heading rate of change.

## Under Development

### MAS v0.20.0
For KSP 1.4.0 - KSP 1.4.4, unreleased.

#### Known Issues
* MAS supports localization in the KSP GUI!  If you are able to provide translations, please take a look at [the localization file](https://github.com/MOARdV/AvionicsSystems/blob/master/GameData/MOARdV/AvionicsSystems/Localization/en-us.cfg).  Currently supported languages are *en-us*.
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KSP 1.4.4 has a bug where aero effects (re-entry flames) can appear inside the IVA.  When these effects are active, colliders (buttons) inside the effects are not clickable.  This is a stock bug.

#### ATTENTION Players
* MAS uses its own maneuver planner (accessible from the MFD2 PLAN page) as well as its own Maneuver Autopilot (accessible from the MFD2 PLAN and MFD2 MNVR pages).  These may be buggy, but I would like feedback on both.  If you prefer using MechJeb to plan or to execute maneuvers, it is still accessible from the MechJeb control panel in the lower-central portion of the MRK-DM IVA.
* MFD2 (the modern MAS MFD design) now has an [operations guide](https://github.com/MOARdV/AvionicsSystems/wiki/MFD2-Operations-Guide) on the wiki.  This is still a work-in-progress.

#### ATTENTION IVA Prop Makers
* [MASMonitor](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor) page nodes and [MASComponent](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent) no longer support the `range` parameter.  Use `fc.Between(variable, range1, range2)` for threshold mode.  When `blend` is true, use `fc.InverseLerp(variable, range1, range2)` if range1 and range2 are not 0 and 1 respectively (if the range is '0, 1' for blend mode, simple remove the `range` field).  Issue #181.
* The kOS Terminal prop has been ported to MAS.  All keys may be used.  To customize your own prop using that model, take a look at the config in MOARdV/MAS_ASET/kOSTerminal.

#### Fixes
* No fixes.

#### New Features
* The [ROLLING_DIGIT](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#rolling_digit) can be used to simulate a mechanical odometer on a MASMonitor display.  Very old Issue #3.
* MAS monitor pages may now use a [SUB_PAGE](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#sub_page) node, which imports a group of nodes into the page.  These sub-pages allow the MFD creator to assemble libraries of commonly-used components that can be updated by editing a single location, instead of editing multiple files.  Issue #180.
* MAS now has `fc.RoundZero(sourceValue)` to round a value towards zero, as opposed to Floor or Ceiling.  `fc.InverseLerp(value, range1, range2)` will provide the lerp interpolant in the range [0, 1] that results in 'value'.
* `fc.PropellantStageDisplayName(index)` and `fc.ResourceDisplayName(index)` show the display (localized) name of the selected resource, as opposed to the internal resource name.
* Internal changes that should help with performance a little bit more.

## Earlier Releases

* [Releases for KSP 1.4.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.4.x)
* [Releases for KSP 1.3.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.3.x-and-older)

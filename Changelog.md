## Current Release

### MAS v0.20.1
For KSP 1.4.0 - KSP 1.4.4, 3 JUL 2018.

#### Known Issues
* **TRANSLATORS WANTED** MAS supports localization in the KSP GUI.  If you are able to provide translations, please take a look at [the localization file](https://github.com/MOARdV/AvionicsSystems/blob/master/GameData/MOARdV/AvionicsSystems/Localization/en-us.cfg).
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KSP 1.4.4 has a bug where aero effects (re-entry flames) can appear inside the IVA.  When these effects are active, colliders (buttons) inside the effects are not clickable.  This is a stock bug.

#### ATTENTION Players
* MAS uses its own maneuver planner (accessible from the MFD2 PLAN page) as well as its own Maneuver Autopilot (accessible from the MFD2 PLAN and MFD2 MNVR pages).  These *are* buggy, but I would like feedback on both.  If you prefer using MechJeb to plan or to execute maneuvers, it is still accessible from the MechJeb control panel in the lower-central portion of the MRK-DM IVA.
* MFD2 (the modern MAS MFD design) has an [operations guide](https://github.com/MOARdV/AvionicsSystems/wiki/MFD2-Operations-Guide) on the wiki.  This is still a work-in-progress.

#### ATTENTION IVA Prop Makers
* [MASMonitor](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor) page nodes and [MASComponent](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent) no longer support the `range` parameter.  Use `fc.Between(variable, range1, range2)` for threshold mode.  When `blend` is true, use `fc.InverseLerp(variable, range1, range2)` if range1 and range2 are not 0 and 1 respectively (if the range is '0, 1' for blend mode, simple remove the `range` field).  Issue #181.
* The kOS Terminal prop has been ported to MAS.  All keys are functional.  To customize your own prop using that model, take a look at the config in MOARdV/MAS_ASET/kOSTerminal.

#### Fixes
* Divide-by-zero errors caused by some variables being used too soon have been fixed.  Issue #182.
* Issue detecting custom tracked resource converters has been resolved.

#### New Features
* The [ROLLING_DIGIT](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#rolling_digit) can be used to simulate a mechanical odometer on a MASMonitor display.  Very old Issue #3.
* MAS monitor pages may now use a [SUB_PAGE](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#sub_page) node, which imports a group of nodes into the page.  These sub-pages allow the MFD creator to assemble libraries of commonly-used components that can be updated by editing a single location, instead of editing multiple files.  Issue #180.
* MAS now has `fc.RoundZero(sourceValue)` to round a value towards zero, as opposed to Floor or Ceiling.  `fc.InverseLerp(value, range1, range2)` will provide the lerp interpolant in the range [0, 1] that results in 'value'.
* `fc.PropellantStageDisplayName(index)` and `fc.ResourceDisplayName(index)` show the display (localized) name of the selected resource, as opposed to the internal resource name.
* Internal changes that should help with performance a little bit more.

## Under Development

### MAS v0.21.0
For KSP 1.4.0 - KSP 1.4.4, unreleased.

#### Known Issues
* **TRANSLATORS WANTED** MAS supports localization in the KSP GUI.  If you are able to provide translations, please take a look at [the localization file](https://github.com/MOARdV/AvionicsSystems/blob/master/GameData/MOARdV/AvionicsSystems/Localization/en-us.cfg).
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KSP 1.4.4 has a bug where aero effects (re-entry flames) can appear inside the IVA.  When these effects are active, colliders (buttons) inside the effects are not clickable.  This is a stock bug.

#### ATTENTION Players
* MAS uses its own maneuver planner (accessible from the MFD2 PLAN page) as well as its own Maneuver Autopilot (accessible from the MFD2 PLAN and MFD2 MNVR pages).  These *are* buggy, but I would like feedback on both.  If you prefer using MechJeb to plan or to execute maneuvers, it is still accessible from the MechJeb control panel in the lower-central portion of the MRK-DM IVA.
* MFD2 (the modern MAS MFD design) has an [operations guide](https://github.com/MOARdV/AvionicsSystems/wiki/MFD2-Operations-Guide) on the wiki.  This is still a work-in-progress.

#### ATTENTION IVA Prop Makers
* Removed `fc.BodyNumMoons(id)`.  It duplicated `fc.BodyMoonCount(id)`.
* The `fc.Body` functions no longer accept the special `id` values of -1 and -2.  To get the index of the current body, use `fc.CurrentBodyIndex()`.  To get the index of the current target (when it is a body), use `fc.TargetBodyIndex()`.

#### Fixes
* No fixes.

#### New Features
* `fc.HottestPartTemperature(useKelvin)`, `fc.HottestPartMaxTemperature(useKelvin)`, and `fc.HottestPartSign()` provide information on the hottest part, its maximum temperature, and whether it is heating or cooling.
* `nav.TerrainHeight(range, bearing)` returns the height of the terrain (relative to datum) relative to the current vessel.
* MAS includes [MiniAVC](https://forum.kerbalspaceprogram.com/index.php?/topic/173126-141-ksp-avc-add-on-version-checker-plugin-120-miniavc/) to provide players the option to receive update notifications when starting KSP.
* MAS allows the use of `load()` in Lua to create functions dynamically from text.  NOTE: Functions generated using this feature can not be called directly from MAS.  They must be called through a wrapper function in the Lua script file.  Issue #184.
* The [MENU](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#menu) node of a MASPage can be used to create interactive menus from either a static list of ITEM elements, or a dynamically-sized list.  Issue #30.
* `fc.BodyMoonId(id, moonIndex)` provides the body ID for moon number 'moonIndex' orbiting body 'id'.  This allows querying that moon's information directly.
* `fc.CurrentBodyIndex()` and `fc.TargetBodyIndex()` replace the special indices '-1' and '-2' in the fc.Body functions.  This change allows some performance optimizations.
* `fc.BodyCount()` returns the total number of celestial bodies in the database.
* The [COLLIDER_EVENT](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent#collider_event) node supports mouse drag inputs (click the mouse, drag left/right, up/down, or both).  Issue #113.

## Earlier Releases

* [Releases for KSP 1.4.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.4.x)
* [Releases for KSP 1.3.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.3.x-and-older)

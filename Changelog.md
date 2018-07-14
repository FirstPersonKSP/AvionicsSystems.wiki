## Current Release

### MAS v0.21.0
For KSP 1.4.0 - KSP 1.4.4, 10 JUL 2018.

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

## Under Development

### MAS v1.0.0
For KSP 1.4.0 - KSP 1.4.4, unreleased.

#### Known Issues
* **TRANSLATORS WANTED** MAS supports localization in the KSP GUI.  If you are able to provide translations, please take a look at [the localization file](https://github.com/MOARdV/AvionicsSystems/blob/master/GameData/MOARdV/AvionicsSystems/Localization/en-us.cfg).
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KSP 1.4.4 has a bug where aero effects (re-entry flames) can appear inside the IVA.  When these effects are active, colliders (buttons) inside the effects may not be clickable.  This is a stock bug.

#### ATTENTION Players
* MAS uses its own maneuver planner (accessible from the MFD2 PLAN page) as well as its own Maneuver Autopilot (accessible from the MFD2 PLAN and MFD2 MNVR pages).  These *are* buggy, but I would like feedback on both.  If you prefer using MechJeb to plan or to execute maneuvers, it is still accessible from the MechJeb control panel in the lower-central portion of the MRK-DM IVA.
* MFD2 (the modern MAS MFD design) has an [operations guide](https://github.com/MOARdV/AvionicsSystems/wiki/MFD2-Operations-Guide) on the wiki.  This is still a work-in-progress.

#### ATTENTION IVA Prop Makers
* No notices.

#### Fixes
* MFD fonts have been improved (particularly, the Digital-7 font family).  Issue #186.

#### New Features
* `fc.GetThrottleKeyPressed()` will return 1 if the player is pressing any of the keys associated with throttle control (full throttle, cut throttle, throttle up, or throttle down).  Issue #188.

## Earlier Releases

* [Releases for KSP 1.4.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.4.x)
* [Releases for KSP 1.3.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.3.x-and-older)

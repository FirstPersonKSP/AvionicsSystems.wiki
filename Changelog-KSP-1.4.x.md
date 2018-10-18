### MAS v0.21.2
For KSP 1.4.0 - KSP 1.4.5, 21 July 2018.

#### Known Issues
* **TRANSLATORS WANTED** MAS supports localization in the KSP GUI.  If you are able to provide translations, please take a look at [the localization file](https://github.com/MOARdV/AvionicsSystems/blob/master/GameData/MOARdV/AvionicsSystems/Localization/en-us.cfg).
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KSP 1.4.4 has a bug where aero effects (re-entry flames) may appear inside the IVA.  When these effects are active, colliders (buttons) inside the effects may not be clickable.  This is a stock bug.

#### ATTENTION Players
* MAS also includes an IVA for the stock Mk1-3 "Apollo-ish" pod.  This IVA updates the center seat's controls.
* The Yarbrough08 Mk1-1A2 pod has been removed.

#### ATTENTION IVA Prop Makers
* More retro (1960's NASA) props have been added.

#### Fixes
* TRIGGER_EVENT 'autoRepeat' now works correctly.

#### New Features
* `fc.Conditioned(value, defaultValue)` allows a non-zero result for fc.Conditioned failure conditions.  This is ideally suited for animations / rotations / translations where the neutral positions is not the zero position.
* IVA camera pan and pitch limits may be set in MASFlightComputer.  Issue #189.

### MAS v0.21.1
For KSP 1.4.0 - KSP 1.4.4, 14 JUL 2018.

#### Known Issues
* **TRANSLATORS WANTED** MAS supports localization in the KSP GUI.  If you are able to provide translations, please take a look at [the localization file](https://github.com/MOARdV/AvionicsSystems/blob/master/GameData/MOARdV/AvionicsSystems/Localization/en-us.cfg).
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KSP 1.4.4 has a bug where aero effects (re-entry flames) can appear inside the IVA.  When these effects are active, colliders (buttons) inside the effects are not clickable.  This is a stock bug.

#### ATTENTION Players
* MAS includes an IVA for the stock Mk1 pod.  This IVA is minimal, as is appropriate for an early barely-orbital pod.

#### ATTENTION IVA Prop Makers
* Removed `fc.BodyNumMoons(id)`.  It duplicated `fc.BodyMoonCount(id)`.
* The `fc.Body` functions no longer accept the special `id` values of -1 and -2.  To get the index of the current body, use `fc.CurrentBodyIndex()`.  To get the index of the current target (when it is a body), use `fc.TargetBodyIndex()`.
* A number of early NASA-styled switches and buttons have been added.  The ASET DSKY has been imported, although it has not been completed.

#### Fixes
* MFD fonts have been improved (particularly, the Digital-7 font family).  Issue #186.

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
* `fc.GetThrottleKeyPressed()` will return 1 if the player is pressing any of the keys associated with throttle control (full throttle, cut throttle, throttle up, or throttle down).  Issue #188.

---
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

---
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

---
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

---
### MAS v0.18.0
For KSP 1.4.0 - KSP 1.4.3, 16 JUN 2018.

#### Known Issues
* MAS supports localization in the KSP GUI!  If you are able to provide translations, please take a look at [the localization file](https://github.com/MOARdV/AvionicsSystems/blob/master/GameData/MOARdV/AvionicsSystems/Localization/en-us.cfg).  Currently supported languages are *en-us*.
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.

#### ATTENTION Players
* MAS uses its own maneuver planner (accessible from the MFD2 PLAN page) as well as its own Maneuver Autopilot (accessible from the MFD2 PLAN and MFD2 MNVR pages).  These may be buggy, but I would like feedback on both.  If you prefer using MechJeb to plan or to execute maneuvers, it is still accessible from the MechJeb control panel (in the lower-central portion of the MRK-DM IVA).
* MFD2 (the modern MAS MFD design) now has an [operations guide](https://github.com/MOARdV/AvionicsSystems/wiki/MFD2-Operations-Guide) on the wiki.  This is still a work-in-progress.

#### ATTENTION IVA Prop Makers
* The `fc.Propellant` family of functions has changed.  Instead of returning propellant in terms of mass, it returns propellant in terms of units, like the generic resource queries.  There is now a `fc.PropellantDensity()` function that can be used to query the current density of remaining propellant, and a `fc.PropellantMass()` to query the current mass.  Issue #171.

#### New Features
* [COMPOUND_TEXT](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#compound_text) supports a master `variable` to control whether all of the child texts appear or not.
* The [MASIVTOL](github.com/MOARdV/AvionicsSystems/wiki/MASIVTOL) interface can now interact with the Air Park and Rotation Controller features of the WBI VTOL Manager.  It may also query which VTOL Manager features are available.  Issue #169.
* [IMAGE](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#image) MASMonitor nodes can specify `%NAVBALL_ICON%` to select icons from the Navball (prograde, retrograde, etc).  The icon can be configured using `fc.NavballU(iconId)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#fcnavballudouble-iconid)) and its related functions `fc.NavballV(iconId)`, `fc.NavballR(iconId)`, `fc.NavballG(iconId)`, and `fc.NavballB(iconId)`.  Issue #174.
* `nav.PlayNavAidIdentifier(radioId, volume, stopCurrent)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASINavigation#navplaynavaididentifierdouble-radioid-double-volume-bool-stopcurrent)) will play the three-letter Morse Code sequence identifying the navigation beacon selected by `radioId`.  Issue #87.
* `fc.PlayMorseSequence(sequence, volume, stopCurrent)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#fcplaymorsesequencestring-sequence-double-volume-bool-stopcurrent)) will play any arbitrary string of letters and blanks as a Morse Code sequence.  Issue #87.
* `fc.SuicideBurnTime()` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy3#fcsuicideburntime)) provides an estimate of how many seconds a vessel can wait before it must start a maximum-thrust burn to kill velocity before lithobraking.  Issue #137.
* MAS can add Kerbin's ground stations to the KSP custom waypoints table.  This feature can be triggered using the [MAS Settings](https://github.com/MOARdV/AvionicsSystems/wiki/MAS-Settings) dialog from the Space Center scene.  Issue #175.
* `fc.LandingTime()` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#fclandingtime)) returns the time until impact, or 0 if the current orbit does not intercept the surface.
* MAS supports interactions with [Kerbal Engineer Redux](https://github.com/MOARdV/AvionicsSystems/wiki/MASIKerbalEngineer).  The current list of supported functions is limited, but it may grow in the future.  Issue #176.

---
### MAS v0.17.0
For KSP 1.4.0 - KSP 1.4.3, 11 June 2018.

#### Known Issues
* MAS supports localization in the KSP GUI!  If you are able to provide translations, please take a look at [the localization file](https://github.com/MOARdV/AvionicsSystems/blob/master/GameData/MOARdV/AvionicsSystems/Localization/en-us.cfg).  Currently supported languages are *en-us*.
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.

#### ATTENTION Players
* MAS uses its own maneuver planner (accessible from the MFD2 PLAN page) as well as its own Maneuver Autopilot (accessible from the MFD2 PLAN and MFD2 MNVR pages).  These may be buggy, but I would like feedback on both.  If you prefer using MechJeb to plan or to execute maneuvers, it is still accessible from the MechJeb control panel (in the lower-central portion of the MRK-DM IVA).
* MFD2 (the modern MAS MFD design) now has an [operations guide](https://github.com/MOARdV/AvionicsSystems/wiki/MFD2-Operations-Guide) on the wiki.  This is still a work-in-progress.
* MFD2 now has a page to access some VTOL manager functionality from the WBI VTOL Manager mod (page accessed from the STBY / Standby page, select VTOL).  It also has a configurable Primary Flight Display page for aircraft operations (from the STBY page, select FLIGHT).  This PFD has several panels that can be reconfigured using the left/right and up/down arrows on the MFD.

#### Fixes
* `fc.SurfaceHorizontalSpeed()` and `fc.SurfaceForwardSpeed()` now return speed in meters/sec (like the documentation says they should do), instead of values between -1 and +1.
* Terminal velocity computations for `fc.TerminalVelocity()` are more stable at low speeds, and more accurate in flight.
* MASCamera no longer throws exceptions when a vessel equipped with MASCamera modules enters physics range.  Issue #173.

#### New Features
* MAS can interact with the Wild Blue Industries VTOL Manager, as found in the [Flying Saucers](https://forum.kerbalspaceprogram.com/index.php?/topic/173857-14x-pre-release-live-kerbal-flying-saucers-build-flying-saucers-in-ksp/) mod.  Interaction is presently limited to controlling thrust vector direction and hover mode.  Issue #169.
* The [MASFlightComputer](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputer) now supports running an optional startup script when it initializes, allowing IVA-specific customization of the MAS state.
* The [Resource Converter](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy3#resource-converter-category) category contains functions for interacting with parts that have ModuleResourceConverter.  The IVA creator can register for resource conversions that need to be tracked by using `startupScript` in MASFlightComputer, as mentioned in the previous entry.  Once a resource is registered, these functions to control toggling the tracked resource converters on or off, tracking how much resource they generate, or even whether they were installed.  By default, MAS installs "ElectricCharge" in group 0, which is used by the Fuel Cell functions in the Power category.  Issue #170.
* MASMonitor now supports [COMPOUND_TEXT](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#compound_text) nodes, which can be used to display checklists that automatically remove completed tasks, or prioritized notification systems.  Issue #6. (yes, it's one of the first issues I opened)
* `fc.GravityForce()` provides the effect of gravity on the vessel, in kN.  `fc.LiftUpForce()` provides the force of lift directly opposed to gravity.
* [LINE_STRING](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#line_string) has a `loop` configuration parameter to automatically generate closed-loop polygons without having to duplicate the first vertex.

---
### MAS v0.16.0
For KSP 1.4.0 - KSP 1.4.3, 1 June 2018.

#### Known Issues
* MAS supports localization in the KSP GUI!  If you are able to provide translations, please take a look at [the localization file](https://github.com/MOARdV/AvionicsSystems/blob/master/GameData/MOARdV/AvionicsSystems/Localization/en-us.cfg).  Currently supported languages are *en-us*.
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* [LINE_STRING](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#line_string) segments occasionally appear as bowties.  In addition, the texture UV pattern repeats at a different rate on line segments that are a different length.  Both of these are Unity issues.  **NOTE:** The Unity update should have fixed this issue.  It has not been verified.

#### ATTENTION Players
* MAS uses its own maneuver planner (accessible from the MFD2 PLAN page) as well as its own Maneuver Autopilot (accessible from the MFD2 PLAN and MFD2 MNVR pages).  These may be buggy, but I would like feedback on both.  If you prefer using MechJeb to plan or to execute maneuvers, it is still accessible from the MechJeb control panel (in the lower-central portion of the MRK-DM IVA).
* MFD2 (the modern MAS MFD design) now has an [operations guide](https://github.com/MOARdV/AvionicsSystems/wiki/MFD2-Operations-Guide) on the wiki.  This is still a work-in-progress.

#### ATTENTION IVA Prop Makers
* MFD2's maneuver control pages now use the (still experimental) MAS Maneuver Autopilot (see New Features, below).  MechJeb is no longer required to execute maneuver nodes automatically.
* The ASET_HUD has been imported to MAS (prop name MAS_ASET_HUD).  This prop requires [ASET Avionics](http://forum.kerbalspaceprogram.com/index.php?/topic/116479-aset-avionics-pack-v-20-for-the-modders-who-create-iva/) to be installed.

#### Fixes
* MFD1's engine status page no longer throws an error due to a function name changing in a previous MAS version.
* -force-glcore on Windows no longer causes textures, the nav ball, and most other MFD components to disappear.  Issue #168.

#### New Features
* `fc.SetBodyTarget(id)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#fcsetbodytargetobject-id)) allows MAS to target any body using either the numeric index of the body or its name.  Issue #162.
* The [MAS Maneuver Autopilot](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#autopilot-category) is now available.  Issue #137.
* The [INT_LIGHT](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent#int_light) component may now control the color and intensity of interior lights in addition to switching them on or off.  Issue #164.
* MAS's FixedUpdate processing overhead has been reduced.  Local testing has shown about a 20% reduction in time spent updating variables.  This change may help lower-spec computers.  Issue #166.

---
### MAS v0.15.0 / v0.15.1
For KSP 1.4.0 - KSP 1.4.3, 24 May 2018.

#### Known Issues
* MAS supports localization in the KSP GUI!  If you are able to provide translations, please take a look at [the localization file](https://github.com/MOARdV/AvionicsSystems/blob/master/GameData/MOARdV/AvionicsSystems/Localization/en-us.cfg).  Currently supported languages are *en-us*.
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* [LINE_STRING](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#line_string) segments occasionally appear as bowties.  In addition, the texture UV pattern repeats at a different rate on line segments that are a different length.  Both of these are Unity issues.  **NOTE:** The Unity update should have fixed this issue.  It has not been verified.

#### Fixes
* The closest approach computations should be more stable, and the solver should behave better with targets orbiting other bodies.  Issue #101.
* Temperature queries always return 0 if there are no applicable components (for instance, `fc.HottestEngineTemperature()` will return 0 if there are no engines).  Previously, these values returned 0 for Kelvin, or -273.15 for Celsius.
* LINE_GRAPH functionality has been restored.
* MAS Radio Navigation Beacons are no longer added to the custom waypoints database by default.  Instead, the player must opt-in from the [MAS Settings](https://github.com/MOARdV/AvionicsSystems/wiki/MAS-Settings) dialog in the Space Center scene.  Issue #161.

#### New Features
* `fc.TargetClosestApproachSpeed()` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy3#fctargetclosestapproachspeed)) and `fc.ManeuverNodeTargetClosestApproachSpeed()`([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#fcmaneuvernodetargetclosestapproachspeed)) report the relative speed of a target at closest approach, and at closest approach after the scheduled maneuver node.  Issue #157.
* `fc.ActionGroupActiveMemo(groupID)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#fcactiongroupactivememodouble-groupid)) and `fc.ActionGroupMemo(groupID, active)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#fcactiongroupmemodouble-groupid-bool-active)) report the action group memo as specified in the ship's description.  This feature works the same as RPM's AGMEMO.  Issue #147.
* `fc.Select(condition, trueValue, falseValue)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy3#fcselectbool-condition-object-truevalue-object-falsevalue)) can be used to return one of two different values depending on `condition`.
* Some internal code changes may reduce the impact MAS has on games with many vessels / debris.  Issue #159.
* The [POLYGON](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#polygon) MASMonitor node allows the creation of arbitrary solid-filled polygons on an MFD display.  These polygons can have variable colors, and all vertices can be variable (allowing the shape to be altered).  Issue #158.
* `fc.ResourceStageMass(id)` and `fc.ResourceStageMassMax(id)` returns the mass of the selected resource available to the current stage, and the maximum mass of that resource on the current stage.  Issue #160.
* Methods related to [Cargo Bays](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#cargo-bay) have been added.  These work with ModuleAnimateGeneric cargo bays (such as the stock 1.25m Service Bay).  Issue #160.
* The MechJeb [Ascent Autopilot and Guidance](https://github.com/MOARdV/AvionicsSystems/wiki/MASIMechJeb#ascent-autopilot-and-guidance-category) Category now supports controlling "Force Roll" during the ascent guidance, as well as setting both the vertical roll and turn roll values.  Issue #154.
* The [MAS Attitude Control](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#autopilot-category) is the first autopilot for MAS.  It provides attitude control similar to the advanced MechJeb SASS modes.  Issue #137.

---
### MAS v0.14.0
For KSP 1.4.0 - KSP 1.4.3, released 5 May 2018.

#### Known Issues
* MAS supports localization in the KSP GUI!  If you are able to provide translations, please take a look at [the localizations file](https://github.com/MOARdV/AvionicsSystems/blob/master/GameData/MOARdV/AvionicsSystems/Localization/en-us.cfg).  Currently supported languages are *en-us*.
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* [LINE_STRING](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#line_string) segments occasionally appear as bowties.  In addition, the texture UV pattern repeats at a different rate on line segments that are a different length.  Both of these are Unity issues.  **NOTE:** The Unity update should have fixed this issue.  It has not been verified.

#### ATTENTION IVA Prop Makers
* `parachute.Available()` has been renamed to `parachute.RealChuteAvailable()` to make it clear that it's specific to whether RealChute is installed.
* The [Prop Config](https://github.com/MOARdV/AvionicsSystems/wiki/Prop-Config) tool is now available for MAS.  This tool allows for the automation of prop configuration.  Issue #135.
* Many of the prop configs in MAS_ASET have been processed by the Prop Config tool.  In most cases, this will have no effect on an IVA.  However, a small number of nearly-identical props were removed, a few had stylistic changes, and some have new names.  In particular, the original MFD1 mode buttons have been removed.  You are recommended to delete the MAS_ASET directory and overwrite it when updating.
* Error reporting for incorrect parameters is improved.  Instead of a NullReferenceException, MAS will tell you that a parameter did not match what MAS expected, and it will tell you the variable that it was evaluating.  Issue #155.

#### Fixes
* Multiple [VERTICAL_BAR](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#vertical_bar) texture and position errors have been fixed. Issue #123.
* The FoV marker for the [MASCamera](https://github.com/MOARdV/AvionicsSystems/wiki/MASCamera) has been fixed so that it updates for animated cameras.  Issue #133.
* Multiple [MASCamera](https://github.com/MOARdV/AvionicsSystems/wiki/MASCamera) modules may be installed on a single part, with each module containing unique MODE settings.  Issue #133.
* `transfer.MatchPlane()` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASITransfer#transfermatchplane)) now does not increase relative inclination for some maneuvers.  Issue #107.
* Multiple props that were still referencing `realchute` instead of `parachute` were updated.
* Various bugs related to the atmosphere/skybox in [MASCamera](https://github.com/MOARdV/AvionicsSystems/wiki/MASCamera) rendering on the MFD have been fixed.  Issue #139.
* MAS props no longer stop updating when using internal camera views (such as double-clicking IVA windows). Issue #152.

#### New Features
* `fc.Lift()` and `fc.Drag()` return the lift force and drag force on the vessel, in kN.  `fc.DragAccel()` returns the effect of drag on the vessel in m/s^2.  `fc.TerminalVelocity()` reports the current terminal velocity, or 0 if the vessel is out of the atmosphere.  Issue #122.
* `fc.GetActiveEnginesGimbal()` returns 1 if any currently-active engines have a gimbal.  Issue #126.
* The `position`, `sourceColor`, and `borderColor` fields for VERTICAL_BAR and HORIZONTAL_BAR accept variables.  Issue #123
* `fc.Acceleration()` has been renamed `fc.AccelEngines()`.  New acceleration methods `fc.Acceleration()` (net acceleration), `fc.AccelTop()`, `fc.AccelForward()`, `fc.AccelRight()`, `fc.AccelUp()`, `fc.AccelSurfacePrograde()`, `fc.AccelSurfaceForward()`, and `fc.AccelSurfaceRight()` have been added to the [Speed, Velocity, and Acceleration](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy3#speed-velocity-and-acceleration-category) category.  Issue #121.
* RCS translation control and rotation control can be queried, toggled, and enabled/disabled using `fc.GetRCSRotate()`, `fc.GetRCSTranslate()`, `fc.ToggleRCSRotate()`, `fc.ToggleRCSTranslate()`, `fc.SetRCSRotate(bool)`, and `fc.SetRCSTranslate(bool)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#rcs-category)).  Issue #128.
* [TEXT](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#text) page nodes support the use of variables for `position`.  Issue #130.
* The [Thermal](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy3#thermal-category) category has multiple new methods: `fc.InternalMaxTemperature(bool)` for max pod internal temperature, `fc.InternalTemperatureSign()` to indicate warming/cooling.  `fc.PodTemperature(bool)`, `fc.PodMaxTemperature(bool)`, and `fc.PodTemperatureSign()` for pod skin temperature.  `fc.HeatShieldTemperature(bool)`, `fc.HeatShieldMaxTemperature(bool)`, and `fc.HeatShieldTemperatureSign()` for the hottest heat shield.  `fc.HottestEngineTemperatureSign()` for heating/cooling of the hottest engine.  `fc.HottestEngineTemperatureMax(bool)` has been renamed `fc.HottestEngineMaxTemperature(bool)` to be consistent with the other methods.  Issue #120.
* The MASClimateControl module and methods related to it have been removed.
* `fc.GetReactionWheelAuthority()` and `fc.SetReactionWheelAuthority(authority)` allow changing reaction wheel authority in-flight.  Issue #22.
* The [Gear](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#gear-category) category now includes `fc.GearCount()`, `fc.GearBrokenCount()`, `fc.GearMoving()`, `fc.GearPosition()`, and `fc.GearStress()`.  Issue #125.
* The `[n]` or `[n#]` tag ([see](https://github.com/MOARdV/AvionicsSystems/wiki/Formatted-Rich-Text#newline-tag-n-or-n)) may be used to create vertical text in [TEXT](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#text) nodes of a MASMonitor.  Issue #136.
* [COLOR_SHIFT](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent#color_shift) and [TEXT_LABEL](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent#text_label) `activeColor` and `passiveColor` fields support variables for the color channels (R, G, B, and A).  [LINE_GRAPH](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#line_graph) `borderColor` and `sourceColor` fields likewise support variables for the color channels.  Issue #74.
* `fc.ActiveDockingPortCamera()` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#fcactivedockingportcamera)) returns the name of a MASCamera attached to the current reference transform when that transform is a docking port.
* `fc.GetCameraMaxTilt(index)`, `fc.GetCameraMinTilt(index)`, `fc.GetCameraMaxPan(index)`, and `fc.GetCameraMinPan(index)` in the [Camera](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#cameras-category) section report the maximum and minimum tilt and pan limits of the selected camera.  Issue #133.
* `fc.ActiveDockingPortCamera()` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#fcactivedockingportcamera)) returns the name of the [MASCamera](https://github.com/MOARdV/AvionicsSystems/wiki/MASCamera) installed on the current reference transform when that transform is a docking port.  If the reference transform is not a docking port, this function returns "", indicating "no active camera".  Issue #133.
* Unnamed [MASCamera](https://github.com/MOARdV/AvionicsSystems/wiki/MASCamera) modules will automatically be named and numbered, "Camera #" by default (ie, "Camera 1", or "Dock #" if the camera is on a docking port.  Cameras with duplicate names will automatically be numbered (ie, if two cameras are called "ExtCam", MAS will name them "ExtCam 1" and "ExtCam 2").  Issue #133.
* [MASCameraMount](https://github.com/MOARdV/AvionicsSystems/wiki/MASCamera#mascameramount) is a new part module that controls a pan transform and tilt transform on a camera's part.  This allows for the part to move as the camera is panned or tilted.  **NOTE:** This functionality was previously part of MASCamera (`panTransformName` and `tiltTransformName`), so any cameras including those fields need to updated to add the new MASCameraMount module.  Issue #133.
* `engine.GetCoreThrottle(engineId)`, `engine.GetAfterburningThrottle(engineId)`, `engine.GetCurrentJetTemperature(engineId, useKelvin)`, and `engine.GetMaxJetTemperature(engineId, useKelvin)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASIEngine#aje-jet-category)) report the core throttle and afterburning throttle positions and the current and maximum temperatures for Advanced Jet Engines jet engines (ModuleEnginesAJEJet).  Issue #56.
* [MASComponent](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent) modules now support an optional `startupScript`.  Issue #148.
* The [MASFlightComputer](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputer) module supports a new optional field, `powerOnVariable`.  When present, this variable can affect the results of `fc.Conditioned()`.  Refer to [Power Disruption](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputer#power-disruption) for details.  Issue #146.
* The MRK-DM IVA has had some minor updates, in addition to some MFD page updates.
* [TEXTURE_SHIFT](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent#texture_shift) supports variables for both `startUV` and `endUV` fields.  Issue #151.

---
### MAS v0.13.0
For KSP 1.4.0 - KSP 1.4.3, released 18 March 2018.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* [LINE_STRING](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#line_string) segments occasionally appear as bowties.  In addition, the texture UV pattern repeats at a different rate on line segments that are a different length.  Both of these are Unity issues.  **NOTE:** The Unity update should have fixed this issue.  It has not been verified.

#### ATTENTION IVA Prop Makers
* The `realchute` module, [MASIRealChute](https://github.com/MOARdV/AvionicsSystems/wiki/MASIRealChute), was renamed to `parachute` in v0.13.0.  Errors will occur if any props attempt to call `realchute`.  Issue #108.

#### New Features
* `fc.BodyIsMoon(id)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#fcbodyismoonobject-id)) returns 0 if the body orbits the sun, 1 if it is a moon of another body.  `fc.BodyParent(id)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#fcbodyparentobject-id)) returns the id of the parent of the selected body.  Issue #114.

#### Fixes
* Shaders and code updated for Unity 2017.1.3p1.  Issue #117.
* `fc.SIFormatValue()` guards against NaN and INF values.  Issue #90.

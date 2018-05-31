## Current Release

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

## Under Development

### MAS v0.16.0
For KSP 1.4.0 - KSP 1.4.3, unreleased.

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

## Earlier Releases

* [Releases for KSP 1.4.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.4.x)
* [Releases for KSP 1.3.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.3.x-and-older)

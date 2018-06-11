## Current Release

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


## Under Development

### MAS v0.17.0
For KSP 1.4.0 - KSP 1.4.3, unreleased.

#### Known Issues
* MAS supports localization in the KSP GUI!  If you are able to provide translations, please take a look at [the localization file](https://github.com/MOARdV/AvionicsSystems/blob/master/GameData/MOARdV/AvionicsSystems/Localization/en-us.cfg).  Currently supported languages are *en-us*.
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* [LINE_STRING](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#line_string) segments occasionally appear as bowties.  In addition, the texture UV pattern repeats at a different rate on line segments that are a different length.  Both of these are Unity issues.  **NOTE:** The Unity update should have fixed this issue.  It has not been verified.

#### ATTENTION Players
* MAS uses its own maneuver planner (accessible from the MFD2 PLAN page) as well as its own Maneuver Autopilot (accessible from the MFD2 PLAN and MFD2 MNVR pages).  These may be buggy, but I would like feedback on both.  If you prefer using MechJeb to plan or to execute maneuvers, it is still accessible from the MechJeb control panel (in the lower-central portion of the MRK-DM IVA).
* MFD2 (the modern MAS MFD design) now has an [operations guide](https://github.com/MOARdV/AvionicsSystems/wiki/MFD2-Operations-Guide) on the wiki.  This is still a work-in-progress.
* MFD2 now has a page to access some VTOL manager functionality from the WBI VTOL Manager mod (page accessed from the STBY / Standby page, select VTOL).  It also has a configurable Primary Flight Display page for aircraft operations (from the STBY page, select FLIGHT).  This PFD has several panels that can be reconfigured using the left/right and up/down arrows on the MFD.

#### ATTENTION IVA Prop Makers
* No notices

#### Fixes
* `fc.SurfaceHorizontalSpeed()` and `fc.SurfaceForwardSpeed()` now return speed in meters/sec (like the documentation says they should do), instead of values between -1 and +1.
* Terminal velocity computations for `fc.TerminalVelocity()` are more stable at low speeds, and more accurate in flight.
* MASCamera no longer throws exceptions when a vessel equipped with MASCamera modules enters physics range.  Issue #173.

#### New Features
* MAS can interact with the Wild Blue Industries VTOL Manager, as found in the [Flying Saucers](https://forum.kerbalspaceprogram.com/index.php?/topic/173857-14x-pre-release-live-kerbal-flying-saucers-build-flying-saucers-in-ksp/) mod.  Interaction is presently limited to controlling thrust vector direction and hover mode.  Issue #169.
* The [MASFlightComputer](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputer) now supports running an optional startup script when it initializes, allowing IVA-specific customization of the MAS state.
* The [Resource Converter](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy3#resource-converter-category) category contains functions for interacting with parts that have ModuleResourceConverter.  The IVA creator can register for resource conversions that need to be tracked by using `startupScript` in MASFlightComputer, as mentioned in the previous entry.  Once a resource is registered, these functions to control toggling the tracked resource converters on or off, tracking how much resource they generate, or even whether they were installed.  By default, MAS installs "ElectricCharge" in group 0, which is also used by the Fuel Cell functions in the Power category.  Issue #170.
* MASMonitor now supports [COMPOUND_TEXT](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#compound_text) nodes, which can be used to display checklists that automatically remove completed tasks, or prioritized notification systems.  Issue #6. (yes, it's one of the first issues I opened)
* `fc.GravityForce()` provides the effect of gravity on the vessel, in kN.  `fc.LiftUpForce()` provides the force of lift directly opposed to gravity.
* [LINE_STRING](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#line_string) has a `loop` configuration parameter to automatically generate closed-loop polygons without having to duplicate the first vertex.

## Earlier Releases

* [Releases for KSP 1.4.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.4.x)
* [Releases for KSP 1.3.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.3.x-and-older)

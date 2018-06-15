## Current Release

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


## Under Development

### MAS v0.18.0
For KSP 1.4.0 - KSP 1.4.3, unreleased.

#### Known Issues
* MAS supports localization in the KSP GUI!  If you are able to provide translations, please take a look at [the localization file](https://github.com/MOARdV/AvionicsSystems/blob/master/GameData/MOARdV/AvionicsSystems/Localization/en-us.cfg).  Currently supported languages are *en-us*.
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.

#### ATTENTION Players
* MAS uses its own maneuver planner (accessible from the MFD2 PLAN page) as well as its own Maneuver Autopilot (accessible from the MFD2 PLAN and MFD2 MNVR pages).  These may be buggy, but I would like feedback on both.  If you prefer using MechJeb to plan or to execute maneuvers, it is still accessible from the MechJeb control panel (in the lower-central portion of the MRK-DM IVA).
* MFD2 (the modern MAS MFD design) now has an [operations guide](https://github.com/MOARdV/AvionicsSystems/wiki/MFD2-Operations-Guide) on the wiki.  This is still a work-in-progress.

#### ATTENTION IVA Prop Makers
* The `fc.Propellant` family of functions has been changed.  Instead of returning propellant in terms of mass, it returns propellant in terms of units, like the generic resource queries.  There is now a `fc.PropellantDensity()` function that can be used to query the current density of remaining propellant, and a `fc.PropellantMass()` to query the current mass.  Issue #171.

#### Fixes
* No fixes

#### New Features
* [COMPOUND_TEXT](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#compound_text) supports a master `variable` to control whether all of the child texts appear or not.
* The [MASIVTOL](github.com/MOARdV/AvionicsSystems/wiki/MASIVTOL) interface can now interact with the Air Park and Rotation Controller features of the WBI VTOL Manager.  It may also query which VTOL Manager features are available.  Issue #169.
* [IMAGE](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#image) MASMonitor nodes can specify `%NAVBALL_ICON%` to select icons from the Navball (prograde, retrograde, etc).  The icon can be configured using `fc.NavballU(iconId)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#fcnavballudouble-iconid)) and its related functions `fc.NavballV(iconId)`, `fc.NavballR(iconId)`, `fc.NavballG(iconId)`, and `fc.NavballB(iconId)`.  Issue #174.
* `nav.PlayNavAidIdentifier(radioId, volume, stopCurrent)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASINavigation#navplaynavaididentifierdouble-radioid-double-volume-bool-stopcurrent)) will play the three-letter Morse Code sequence identifying the navigation beacon selected by `radioId`.  Issue #87.
* `fc.PlayMorseSequence(sequence, volume, stopCurrent)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#fcplaymorsesequencestring-sequence-double-volume-bool-stopcurrent)) will play any arbitrary string of letters and blanks as a Morse Code sequence.  Issue #87.
* `fc.SuicideBurnTime()` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy3#fcsuicideburntime)) provides an estimate of how many seconds a vessel can wait before it must start a maximum-thrust burn to kill velocity before lithobraking.  Issue #137.
* MAS can add Kerbin's ground stations to the KSP custom waypoints table.  This feature can be triggered using the [MAS Settings](https://github.com/MOARdV/AvionicsSystems/wiki/MAS-Settings) dialog from the Space Center scene.  Issue #175.

## Earlier Releases

* [Releases for KSP 1.4.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.4.x)
* [Releases for KSP 1.3.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.3.x-and-older)

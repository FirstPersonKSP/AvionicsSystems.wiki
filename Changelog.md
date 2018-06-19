## Current Release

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


## Under Development

### MAS v0.19.0
For KSP 1.4.0 - KSP 1.4.3, unreleased.

#### Known Issues
* MAS supports localization in the KSP GUI!  If you are able to provide translations, please take a look at [the localization file](https://github.com/MOARdV/AvionicsSystems/blob/master/GameData/MOARdV/AvionicsSystems/Localization/en-us.cfg).  Currently supported languages are *en-us*.
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.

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

## Earlier Releases

* [Releases for KSP 1.4.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.4.x)
* [Releases for KSP 1.3.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.3.x-and-older)

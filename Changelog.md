## Current Release

### MAS v1.2.0
For KSP 1.9.1, 19 August 2020.

**ATTENTION PLAYERS:** Starting with MAS 1.2.0, MAS includes a Module Manager patch that replaces all of the stock RPM props with MAS-enabled props.  If, for some reason, you do not want your RPM IVAs upgraded, you will need to rename GameData/MOARdV/Patches/JsiToMasUpgrade.cfg.

**NOTE:** A partial ASET Avionics and ASET Props upgrade patch is in progress.  It is disabled by default.  To experiment with it, please rename GameData/MOARdV/Patches/AsetToMasUpgrade.nocfg to GameData/MOARdV/Patches/AsetToMasUpgrade.cfg.

#### Known Issues
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.
* ASET Avionics and ASET Props RPM to MAS upgrade is incomplete.  Issue #277.
* The HORIZON MASMonitor component is not working correctly.  Issue #302.

#### Fixes
* The MASMonitor [LINE_GRAPH](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#line_graph) has been fixed.
* Localization strings are now handled correctly by `fc.TargetName()`.

#### New Features
* MAS replaces the core JSI RPM props in IVAs with MAS-enabled versions, and MAS adds everything needed to update the IVA to a MAS-enabled IVA.
* MAS can control the MechJeb SmartASS Force Roll feature.  Functions are available to set the roll angle, query the roll angle, and query or change the state of the Enable feature.  Issue #294.
* The [TEXTURE_REPLACEMENT](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent#texture_replacement) MASComponent allows parts of a prop's texture to be replaced.  This feature is a more flexible version of the JSIInternalFlagDecal in RPM that allows textures other than the current mission flag to be used.  Issue #297.
* COLLIDER_EVENT and COLLIDER_ADVANCED no longer require `volume` if `sound` is used.  `volume` defaults to 1.0 if it is omitted.
* `fc.GetSASModeName(double mode)` returns the localized name for the SAS mode selected by the mode parameter.
* The [Prop Config](https://github.com/MOARdV/AvionicsSystems/wiki/Prop-Config) tool generates config files only if the config file is missing, or it is older than the XML file that defines it.  The `--force` parameter will force the config files to regenerate, even if they are newer.
* `fc.PeriodRandom(double period)` returns a random number in the range of 0 to 1 that changes at `period` frequency in Hertz.
* The [`%PROPCOUNT%`](https://github.com/MOARdV/AvionicsSystems/wiki/Keyword#propcount) keyword provides the number of props in the current IVA.
* `fc.TargetVesselIndex()` returns the index of the currently-targeted vessel for use with the other TargetVessel queries.
* `fc.BodyDistance(id)` returns the distance from the active vessel to the selected celestial body.
* MAS can interact with grapples (arming/disarming, releasing them, reporting status). See the Grapple category for available functions.
* `fc.HasDock()` returns 1 if a primary dock is installed on the current vessel.
* `fc.DockedObjectName()` returns the name of the object that the vessel is docked to.
* `fc.LandingSpeed()` returns a rough estimate of the speed of the vessel when it impacts the surface, based on current thrust.  Issue #298.
* INTERNAL_TEXT has been added to allow MAS to interact with the KSP stock "LED Speed Panel" prop.  Prop makers should not use it under normal circumstances.  It's intended to be used only with this specific prop to allow RPM feature parity.  Issue #301.
* `fc.TargetOrbitPeriod()` returns the orbital period of the current target, in seconds.
* `fc.ScienceDataTotal()` returns the total size of the science data carried aboard the vessel, in Mits.


## Under Development

### MAS v1.3.0
For KSP 1.9.1, unreleased.

**ATTENTION PLAYERS:** Starting with MAS 1.2.0, MAS includes a Module Manager patch that replaces all of the stock RPM props with MAS-enabled props.  If, for some reason, you do not want your RPM IVAs upgraded, you will need to rename GameData/MOARdV/Patches/JsiToMasUpgrade.cfg.

**NOTE:** A partial ASET Avionics and ASET Props upgrade patch is in progress.  It is disabled by default.  To experiment with it, please rename GameData/MOARdV/Patches/AsetToMasUpgrade.nocfg to GameData/MOARdV/Patches/AsetToMasUpgrade.cfg.

#### Known Issues
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.
* The HORIZON MASMonitor component is not working correctly.  Issue #302.

#### Fixes

#### New Features

## Earlier Releases

* [Releases for KSP 1.8.x and 1.9.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.8.x-and-1.9.x)
* [Releases for KSP 1.7.x and earlier](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.7.x-and-older)

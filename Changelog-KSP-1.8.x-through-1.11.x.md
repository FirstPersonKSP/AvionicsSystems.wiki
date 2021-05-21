### MAS 1.2.2
For KSP 1.11.0, 19 December 2020.

**ATTENTION PLAYERS:** MAS includes a Module Manager patch that replaces all of the stock RPM props with MAS-enabled props.  If, for some reason, you do not want your RPM IVAs upgraded, you will need to rename GameData/MOARdV/Patches/JsiToMasUpgrade.cfg.

**ATTENTION IVA MAKERS:** A number of props (rotary switches, push buttons, toggle switches) have been renamed so that MAS and ASET props have consistent naming conventions.  MAS includes an MM patch to update existing props in config files to their new names.  Some of the text layout on those props may have changed to be consistent with the ASET props style.

**NOTE:** A partial ASET Avionics and ASET Props upgrade patch is in progress.  It is disabled by default.  To experiment with it, please rename GameData/MOARdV/Patches/AsetToMasUpgrade.nocfg to GameData/MOARdV/Patches/AsetToMasUpgrade.cfg.

#### Known Issues
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.
* The HORIZON MASMonitor component is not working correctly.  Issue #302.

#### Fixes
* Setting or toggling multi-mode engine modes no longer triggers an exception.  Thanks to vulkans22 for finding and diagnosing the issue.  Issue #324.
* Radio Navigation functionality should be working again.  Thanks (again!) to vulkans22 for finding and diagnosing the issue.  Issue #325.

#### New Features
* `fc.FlightUIMode()` returns a number indicating which mode the KSP UI is currently in (staging, docking, map, etc).
* `fc.TimeInDays(time)` converts time (in seconds) into days, accounting for Kerbin's day length.
* `fc.SeekCameraHome(index)` tells the selected camera to reset both its tilt and pan positions to 0.
* `fc.CrewCourage(seatNumber)` and `fc.VesselCrewCourage(crewIndex)` return the courage rating of the Kerbal occupying the selected pod or vessel seat, respectively.
* MAS parses correctly-formatted HTML-style colors in configs (such as the `textColor` field of a MASMonitor TEXT node), such as `#FFFF00` for yellow.  Colors must be either 6 hexadecimal digits (for RGB with an alpha of 255), or 8 hexadecimal digits (for RGBA).
* Many more props, including a number of ASET Avionics conversions by theonegalen.

---
### MAS v1.2.1
For KSP 1.9.1, 21 August 2020.

**ATTENTION PLAYERS:** Starting with MAS 1.2.0, MAS includes a Module Manager patch that replaces all of the stock RPM props with MAS-enabled props.  If, for some reason, you do not want your RPM IVAs upgraded, you will need to rename GameData/MOARdV/Patches/JsiToMasUpgrade.cfg.

**NOTE:** A partial ASET Avionics and ASET Props upgrade patch is in progress.  It was accidentally enabled in this release of MAS.  To disable it, please rename GameData/MOARdV/Patches/AsetToMasUpgrade.cfg to GameData/MOARdV/Patches/AsetToMasUpgrade.nocfg or delete the file.

#### Known Issues
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.
* ASET Avionics and ASET Props RPM to MAS upgrade is incomplete.  Issue #277.
* The HORIZON MASMonitor component is not working correctly.  Issue #302.

#### Fixes
* The alignment crosshairs on the JSI Basic MFD have been fixed (and the associated exception resolved).  Issue #310.

#### New Features
* Some initial resource harvester and resource scanner functions have been added, courtesy cyberKerb.  Pull Request #309.

---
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

---
### MAS v1.1.1
For KSP 1.9.1, 14 July 2020. May work in 1.10.0.

**NOTE:** The beginning of a RasterPropMonitor to MAS upgrade patch is included in this update.  When enabled, it will add a basic MASFlightComputer to any part that includes a RasterPropMonitorComputer module.  This patch will also replace RPM-enabled props with MAS-enabled props.  However, since the patch is not complete, it is disabled by default.  The patch is in GameData/MOARdV/Patches/RpmToMasUpgrade.nocfg.  Renaming this file to RpmToMasUpgrade.cfg will enable it.  Because RPM and MAS do not share data, and this patch is not complete, some props may not work as intended when this patch is enabled.

#### Known Issues
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### Fixes
* Compiled against KSP 1.9.1
* MAS_ASET_ClockTimer prop config now points at the correct location (the prop is finally visible), thanks to SingABrightSong.  Issue #283.
* Cameras now work in Windows.  Issue #285.
* MAS no longer reports an error in the log if MechJeb is not installed.  Issue #290.
* Multi-mode engines no longer trigger an index out of range exception, courtesy forum member Manul.
* KSP 1.10.0 NRE related to changing SAS modes in IVA has been fixed.  Issue #291.
* Navball and atmosphere gauge values work in KSP 1.10.0 IVA, instead of freezing.  Issue #291.
* MAS no longer fails to initialize when launching from launch sites added by mods.  Issue #293.

#### New Features
* VesselViewer is now accessible on the MAS MFD1 prop (when VV is installed), thanks to Kerbas-ad-astra.  Issue #282.

---
### MAS v1.1.0
For KSP 1.8.x, 4 November 2019

#### Known Issues
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### Fixes
* Compiled against KSP 1.8.1

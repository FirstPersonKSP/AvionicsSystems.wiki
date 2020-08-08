## Current Release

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

## Under Development

### MAS v1.1.2
For KSP 1.9.1, unreleased.

**NOTE:** A partial RasterPropMonitor to MAS upgrade patch is included in this update.  When enabled, it will add a basic MASFlightComputer to any part that includes a RasterPropMonitorComputer module.  This patch will also replace RPM-enabled props with MAS-enabled props.  However, since the patch is not complete, it is disabled by default.  The patch is in GameData/MOARdV/Patches/RpmToMasUpgrade.nocfg.  Renaming this file to RpmToMasUpgrade.cfg will enable it.  Because RPM and MAS do not share data, and this patch is not complete, some props may not work as intended when this patch is enabled.  Progress on the patch and prop conversions can be tracked under Issue #277 for ASET props and Issue #295 for JSI/RPM props.

#### Known Issues
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### Fixes

#### New Features
* MAS can control the MechJeb SmartASS Force Roll feature.  Functions are available to set the roll angle, query the roll angle, and query or change the state of the Enable feature.  Issue #294.
* The [TEXTURE_REPLACEMENT](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent#texture_replacement) MASComponent allows parts of a prop's texture to be replaced.  This feature is a more flexible version of the JSIInternalFlagDecal in RPM that allows textures other than the current mission flag to be used.  Issue #297.
* COLLIDER_EVENT and COLLIDER_ADVANCED no longer require `volume` if `sound` is used.  `volume` defaults to 1.0 if it is omitted.
* **fc.GetSASModeName(double mode)** returns the localized name for the SAS mode selected by the mode parameter.
* The [Prop Config](https://github.com/MOARdV/AvionicsSystems/wiki/Prop-Config) tool generates config files only if the config file is missing, or it is older than the XML file that defines it.  The `--force` parameter will force the config files to regenerate, even if they are newer.
* **fc.PeriodRandom(double period)** returns a random number in the range of 0 to 1 that changes at `period` frequency in Hertz.
* The **[%PROPCOUNT%](https://github.com/MOARdV/AvionicsSystems/wiki/Keyword#propcount)** keyword provides the number of props in the current IVA.

## Earlier Releases

* [Releases for KSP 1.8.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.8.x)
* [Releases for KSP 1.7.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.7.x)
* [Releases for KSP 1.6.x and earlier](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.6.x-and-older)

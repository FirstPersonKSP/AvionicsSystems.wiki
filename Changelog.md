## Current Release

### MAS v1.1.0
For KSP 1.8.x, 4 November 2019

#### Known Issues
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### Fixes
* Compiled against KSP 1.8.1

## Under Development

### MAS v1.1.1
For KSP 1.9.1, unreleased.

#### Known Issues
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### Fixes
* Compiled against KSP 1.9.1
* ASET_ClockTimer prop config now points at the correct location (the prop is finally visible), thanks to SingABrightSong.  Issue #283.
* MAS no longer reports an error in the log if MechJeb is not installed.  Issue #290.
* Multi-mode engines no longer trigger an index out of range exception, courtesy forum member Manul.
* KSP 1.10.0 NRE related to changing SAS modes in IVA has been fixed.  Issue #291.
* Navball and atmosphere gauge values work in KSP 1.10.0 IVA, instead of freezing.  Issue #291.
* MAS no longer fails to initialize when launching from launch sites added by mods.  Issue #293.

#### New Features
* VesselViewer is now accessible on the MAS MFD1 prop (when VV is installed), thanks to Kerbas-ad-astra.  Issue #282.

## Earlier Releases

* [Releases for KSP 1.8.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.8.x)
* [Releases for KSP 1.7.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.7.x)
* [Releases for KSP 1.6.x and earlier](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.6.x-and-older)

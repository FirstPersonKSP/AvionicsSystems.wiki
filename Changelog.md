## Current Release

### MAS v0.97.0
For KSP 1.6.0-1.7.0, 27 April 2019.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.  This is a Scatterer issue that may be fixed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### ATTENTION IVA MAKERS
* The MAS_ACTION_GROUP feature is being completely redesigned in a future update.  This change will require updates to any configs that use the feature.

#### Fixes
* NREs triggered when in an IVA that is no longer the active vessel after staging have been corrected.  Issue #269.
* Some potential NREs related to coroutines have been addressed.  Issue #270.

#### New Features
* When Galileo's Planet Pack is installed, the Globus instrument displays Gael instead of Kerbin (MFDs are not updated).  Map courtesy snakeru.  Issue #210.


## Under Development

### MAS v0.97.1
For KSP 1.6.0-1.7.0, unreleased.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.  This is a Scatterer issue that may be fixed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### ATTENTION IVA MAKERS
* The MAS_ACTION_GROUP feature is being completely redesigned a future update.  This change will require updates to any configs that use the feature.

#### Fixes

#### New Features
* `fc.VesselDescription()` returns the vessel description entered in the editor.  Issue #266.

## Earlier Releases

* [Releases for KSP 1.6.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.6.x)
* [Releases for KSP 1.5.x and earlier](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.5.x-and-older)

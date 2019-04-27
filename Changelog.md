## Current Release

### MAS v0.96.0
For KSP 1.6.0-1.6.1, 8 March 2019.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.  This is a Scatterer issue.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### ATTENTION IVA MAKERS
* The MASContextMenu part module was removed.
* The MAS_ACTION_GROUP feature is being completely redesigned for v0.97.0.  This change will require updates to any configs that use the feature.

#### Fixes
* Evaluation ordering problems related to persistent variables have been resolved.  Issue #261.

#### New Features
* The experiments and science types are now sorted based on the experiment ID.
* `fc.ExperimentCount(scienceTypeId)` provides information on how many experiments of the selected type are installed.  Issue #260.
* `fc.ExperimentId(scienceTypeId, experimentIndex)` provides a number suitable for the `experimentId` of various science functions.  Issue #260.
* `fc.ScienceTypeId(scienceTypeName)` provides a number suitable as the `scienceTypeId` parameter for science functions.  Issue #260.

## Under Development

### MAS v0.97.0
For KSP 1.6.0-1.7.0, unreleased.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.  This is a Scatterer issue that may be fixed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### ATTENTION IVA MAKERS
* The MAS_ACTION_GROUP feature is being completely redesigned for v0.98.0.  This change will require updates to any configs that use the feature.

#### Fixes
* NREs triggered when in an IVA that is no longer the active vessel after staging have been corrected.  Issue #269.

#### New Features
* Compiled for KSP 1.7.0.
* When Galileo's Planet Pack is installed, the Globus instrument displays Gael instead of Kerbin (MFDs are not updated).  Map courtesy snakeru.  Issue #210.

## Earlier Releases

* [Releases for KSP 1.6.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.6.x)
* [Releases for KSP 1.5.x and earlier](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.5.x-and-older)

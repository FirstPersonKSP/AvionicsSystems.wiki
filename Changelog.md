## Current Release

### MAS v0.95.4
For KSP 1.6.0-1.6.1, 1 March 2019.

*The MAS Science update.*

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.  This is a Scatterer issue.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### ATTENTION IVA MAKERS
* The MASContextMenu part module is deprecated. It will be removed in v0.96.0.

#### Fixes
* `fc.ResourceStageCurrent(resourceId)` now reports the available resources for the active stage, not the entire vessel.
* `fc.ResourceMax(resourceId)` (and the other 'Max' resource functions) now count the locked resource quantities, not just available quantities.  Issue #256.
* `parachute.DeploymentSafe()` now correctly reports when stock parachute deployment is unsafe vs. risky.  Issue #259.

#### New Features
* `fc.ResourceReserve(resourceId)` (and equivalents for Rcs and Propellant) reports the number of units of the selected resource that are locked (present, but not available for consumption).
* More Science progress: `fc.DataTransmitterCount()` and `fc.DataTransmitterAvailable(transmitterId)` tell you how many transmitters on board can send science, and how which ones are currently available.  `fc.TransmitExperiment(transmitterId, experimentId)` sends the data from one experiment.  Issue #141.
* `fc.TransmitScienceContainer(transmitterId, scienceContainerId)` sends the contents of one science container.  That container may be filled using `fc.CollectExperiments(scienceContainerId)`, queried with `fc.ScienceContainerDataCount(scienceContainerId)` and `fc.ScienceContainerCapacity(scienceContainerId)`, and reviewed with `fc.ReviewScienceContainer(scienceContainerId)`.  Issue #141.
* `fc.RunAvailableExperiment(scienceTypeId)` will run an available experiment (if there is one) for the selected science (experiment) type.  Issue #141.
* `fc.ResetExperiment(experimentId)` resets the selected experiment, dumping whatever data is stored.  Issue #141.
* `fc.DumpScienceContainer(scienceContainerId)` discards all of the data stored in the selected science container.  Issue #141.
* `fc.ExperimentResults(experimentId)` reports the results of an experiment after it has run.  Issue #141.
* `fc.DuplicateExperiment(experimentId)` and `fc.DuplicateScienceType(scienceTypeId)` can be used to determine if a given experiment (or type of experiment) has already been run for the given circumstances.  Issue #141.

## Under Development

### MAS v0.96.0
For KSP 1.6.0-1.6.1, unreleased.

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

## Earlier Releases

* [Releases for KSP 1.6.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.6.x)
* [Releases for KSP 1.5.x and earlier](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.5.x-and-older)

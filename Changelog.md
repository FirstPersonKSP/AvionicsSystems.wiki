## Current Release

### MAS v0.95.3
For KSP 1.6.0-1.6.1, 26 February 2019.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.  This is a Scatterer issue.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### ATTENTION IVA MAKERS
* The MASContextMenu part module is deprecated. It will be removed in v0.96.0.

#### Fixes
* Initialization errors related to IL code generation for certain function signatures has been fixed.  Issue #253.

#### New Features
* `fc.SetPodColorChanger(newState)` and `fc.TogglePodColorChanger()` allow control over a ModuleColorChanger installed on the current IVA's part.  This module typically controls external window glow effects.  `fc.GetPodColorChanger()` returns the current state of the module (on or off), `fc.PodColorChangerExists()` returns 1 if there is a color changer available.
* `fc.SetColorChanger(newState)`, `fc.ToggleColorChanger()`, and `fc.GetColorChanger()` behave similarly to the pod-specific functions, but they apply to all color changer modules.  See also the Color Changer category in [MASFlightComputerProxy](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy) for further details.
* `fc.MASLandingLatitude()`, `fc.MASLandingLongitude()`, `fc.MASLandingAltitude()`, and `fc.MASLandingTime()` return landing predictions generated using only the MAS landing computer, instead of using installed mods when available.  Issue #255.
* `fc.StockDeltaV()` and `fc.StockDeltaVStage()` report the total vessel delta-V and current stage delta-V as computed by the stock KSP delta-V calculator.  Issue #254.

## Under Development

### MAS v0.95.4
For KSP 1.6.0-1.6.1, unreleased.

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

## Earlier Releases

* [Releases for KSP 1.6.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.6.x)
* [Releases for KSP 1.5.x and earlier](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.5.x-and-older)

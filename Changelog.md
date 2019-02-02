## Current Release

### MAS v0.94.0
For KSP 1.6.0-1.6.1, 2 February 2019.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### ATTENTION PROP MAKERS
* `fc.SetHeading(reference, heading, pitch, roll)` is deprecated.  It will be removed in a future update.  Instead, please use `fc.EngageAttitudePilot(reference, heading, pitch, roll)`.

#### Fixes
* The MAS Autopilot is now much better behaved.  Issue #234.

#### New Features
* `fc.ManeuverNodeTotalDV()` reports the total delta V required for the next maneuver node.  Issue #236.
* `fc.EngageAttitudePilot(reference, heading, pitch, roll)` replaces `fc.SetHeading()`.  `fc.EngageAttitudePilot(reference)` will point the vessel at the specified reference without locking roll.  Issue #234.
* More [Science](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy3#science-category) features.

## Under Development

### MAS v0.95.0
For KSP 1.6.0-1.6.1, unreleased.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

## Earlier Releases

* [Releases for KSP 1.6.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.6.x)
* [Releases for KSP 1.5.x and earlier](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.5.x-and-older)

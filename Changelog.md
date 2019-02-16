## Current Release

### MAS v0.94.0
For KSP 1.6.0-1.6.1, 2 February 2019.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.
* Not compatible with MechJeb 2.8.2.  Issue #202.

#### ATTENTION PROP MAKERS
* MAS no longer adds custom waypoints for ground stations and radio navigation beacons.  Issue #239.
* `fc.SetHeading(reference, heading, pitch, roll)` is deprecated.  It will be removed in a future update.  Instead, please use `fc.EngageAttitudePilot(reference, heading, pitch, roll)`.

#### Fixes
* The MAS Autopilot is now much better behaved.  Issue #234.
* `fc.RollDockingAlignment()` has been fixed.  Issue #244.

#### New Features
* `fc.DeployableGearCount()` reports the total number of deployable landing gear.  Issue #233.
* `fc.ManeuverNodeTotalDV()` reports the total delta V required for the next maneuver node.  Issue #236.
* `fc.EngageAttitudePilot(reference, heading, pitch, roll)` replaces `fc.SetHeading()`.  `fc.EngageAttitudePilot(reference)` will point the vessel at the specified reference without locking roll.  Issue #234.
* More [Science](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy3#science-category) features.
* `fc.GroundStationCount()` reports the number of ground stations on Kerbin.  Functions in the [CommNet](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#commnet-category) category also report ground station latitude, longitude, and altitude.  
* `nav.SetWaypointToGroundStation(dsnIndex)` will set the waypoint navigation system to the selected ground station.
* `mechjeb.GetLandingSiteCount()` reports the number of landing sites available to MechJeb.  `mechjeb.LandingSiteLatitude(siteIndex)` reports the latitude of the selected MJ landing site.  Longitude, Altitude, and Name are also available.
* `nav.SetWaypointToLandingSite(siteIndex)` sets the waypoint navigation system to the selected MechJeb landing site.

## Under Development

### MAS v0.95.0
For KSP 1.6.0-1.6.1, unreleased.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.
* Requires MechJeb 2.8.2 or later to interface with MJ.

#### ATTENTION PROP MAKERS
* `fc.SetHeading(reference, heading, pitch, roll)` was removed.  Please use `fc.EngageAttitudePilot(reference, heading, pitch, roll)`.

#### Fixes
* MAS v0.95.0 is compatible with MechJeb 2.8.2.

#### New Features
* `fc.FormatString(format, arg0)` formats a single argument using C# string formatting.  This allows the format string to be a variable.
* `fc.EngageAttitudePilot(reference, heading, pitch)` allows the vessel heading to be fixed towards an off-axis direction without locking roll.
* The MAS attitude control system now has an "UP" reference option for controlling vessel orientation.
* IndicatorADV props have been upgraded for MAS thanks to alexustas.  All current Indicator ADV props have been updated.
* IFMS integrated flight management system has been updated again.

## Earlier Releases

* [Releases for KSP 1.6.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.6.x)
* [Releases for KSP 1.5.x and earlier](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.5.x-and-older)

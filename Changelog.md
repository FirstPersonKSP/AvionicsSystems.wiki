## Current Release

### MAS v0.93.1
For KSP 1.6.0-1.6.1, 19 January 2019.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KCT appears to interfere with MAS functionality.  Issue #221.
* MAS Autopilot has a tendency to overshoot.  It needs tuning.  Issue #234.
* KSP resets the reference transform when switching seats in IVA.  Issue #241.

#### Attention IVA Makers
* MAS_swRotary_GenericIntLight now controls every interior light in an IVA.  It is no longer *required* to make custom switches for IVAs that use different light names, unless you want to have separate control over each light.  Use MAS_swRotary_PointLight_IntLight to control only the "Point light" interior light transforms (which is the previous behavior of GenericIntLight).

#### Fixes
* The GROUND_TRACK monitor feature works again.
* `engine.SetEnginesEnabled(engineId, true)` now works for `engineId` > 0.  Issue #229.
* `fc.GForcesVertical()` has been changed again.  Maybe this time it's right.  Issue #229.
* `fc.ClearManeuverNodes()` no longer leaves maneuver node debris in Map View.  Issue #230.

#### New Features
* `fc.CircularOrbitSpeed(altitude)` returns the orbital speed in m/s to have a circular orbit at the specified altitude.
* The [Launch Site](https://github.com/MOARdV/AvionicsSystems/wiki/MASINavigation#launch-site-category) category provides information about the vessel's launch site.
* `lightName` in INT_LIGHT is now optional.  When omitted, the prop will control every interior light.
* `fc.AppendPersistentDigit(persistentName, digit, maxLength)` allows a persistent to be treated as a numeric input.
* `fc.ToggleResource(resourceId)` toggles the availability of resource containers holding a particular resource.
* The [SUB_PAGE](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#sub_page) MAS_PAGE node now supports nested `SUB_PAGE` entries.

## Under Development

### MAS v0.93.2
For KSP 1.6.0-1.6.1, unreleased.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KCT appears to interfere with MAS functionality.  Issue #221.
* MAS Autopilot has a tendency to overshoot.  It needs tuning.  Issue #234.
* KSP resets the reference transform when switching seats in IVA.  Issue #241.

#### ATTENTION
* The MAS feature that adds optional custom waypoints for ground stations and radio navigation beacons will be removed in v0.94.0.  If you have activated either of these features, you should deactivate them before installing v0.94.0.  MAS v0.94.0 will include new functions to target ground stations or nav beacons without cluttering the custom waypoints database.

#### Fixes
* Missing first menu entry, and NREs with 0-sized menus, have been fixed.  Issue #235.

#### New Features
* `fc.Select(condition, trueValue, falseValue)` accepts numeric values for 'condition' as well as boolean values.
* `fc.BoolToNumber(condition)` returns 1 if 'condition' is true, 0 otherwise.  Issue #237.
* More props, including the initial pages for a new integrated MFD system (it's not complete).
* `fc.TargetAxialDistance()`, `fc.TargetAxialVelocity()`, and `fc.TargetAxialAngle()` provide another representation of target-relative position.  Issue #233.
* `fc.FlightPathAngle(altitude)` returns the angle between the horizon and the orbital vector at the provided altitude.  Issue #233.

## Earlier Releases

* [Releases for KSP 1.6.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.6.x)
* [Releases for KSP 1.5.x and earlier](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.5.x-and-older)

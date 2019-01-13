## Current Release

### MAS v0.92.1
For KSP 1.6.0-1.6.1, 5 January 2019.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KCT appears to interfere with MAS functionality.  Issue #221.

#### ATTENTION IVA Prop Makers
* The 'Moving' functions, such as `fc.GearMoving()`, now return -1, 0, or +1 so that they can indicate which direction the component in question is moving.

#### Fixes
* FAR support is re-enabled.

#### New Features
* New MAS Mk1 Lander Can IVA based on the ASET Mk1 Lander Can, courtesy @snakeru.  PR #218.
* Mk1-3 IVA updated with a "CLEAR NODE" button to clear maneuver nodes, suggested @it0uchpods.
* `fc.CrewEva(double seatNumber)` allows crew to be kicked out of the command pod ... or willingly go on EVA.
* The Engine category now contains methods for controlling [Air Intakes](https://github.com/MOARdV/AvionicsSystems/wiki/MASIEngine#air-intakes-category).
* Launch clamps may now be triggered using `fc.ReleaseLaunchClamps()`.  The number of launch clamps may be queried using `fc.GetLaunchClampCount()`.  Issue #220.
* There is now a [three-state](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy3#fcselectdouble-condition-object-negativevalue-object-zerovalue-object-positivevalue) version of `fc.Select()`.
* `fc.SetBits(persistentName, bits)` and `fc.ClearBits(persistentName, bits)` treat the specified persistent variable as a 32 bit bitfield, allowing bits to be set and cleared.
* The [Math Category](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#math-category) includes bitwise operators (AND, OR, XOR, negation).

## Under Development

### MAS v0.93.0
For KSP 1.6.0-1.6.1, unreleased.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KCT appears to interfere with MAS functionality.  Issue #221.

#### Fixes
* `fc.ReleaseLaunchClamps()` and `fc.GetLaunchClampCount()` actually work now, courtesy @snakeru.
* Trim control / management functions now work.
* The ASET DSKY instrument is now fully implemented.  Issue #222.
* Fixed conflict between the MAS Mk1 lander can and the [ASET Mk1 lander can](https://forum.kerbalspaceprogram.com/index.php?/topic/156131-mk1-lander-can-iva-replacement-by-aset11/).  If the ASET version is installed, it will be enabled.  To use the MAS version, the ASET version needs to be uninstalled.  Issue #228.

#### New Features
* `fc.DeltaVStageMax()` returns the maximum delta-V for the current stage, assuming current atmospheric conditions.
* `fc.MaxRatedThrustkN()` returns the maximum thrust of all active engines, assuming a throttle limit of 100% and maximum ISP.
* `fc.CurrentRatedThrust()` returns the current thrust of active engines as a percentage of maximum possible thrust.
* The Engine [Intakes](https://github.com/MOARdV/AvionicsSystems/wiki/MASIEngine#intakes-category) category has been changed to support any intake types, not just Intake Air.
* `nav.SetWaypointToLaunchSite()` sets the waypoint manager to point at the vessel's launch site (provided the launch site and vessel are in the same SoI).
* New Circular Indicator props and 5-digit LED displays for the common stock resources (power, monoprop, LF, O).
* Finer-grained gimbal control: `fc.GetGimbalPitch()` reports if any active, unlocked gimbals provide pitch control.  `fc.SetGimbalPitch(enable)` can be used to enable or disable pitch control on active, unlocked gimbals.  `fc.ToggleGimbalPitch()` can be used to toggle pitch control.  Equivalent functions for `Yaw` and `Roll` were added.
* More detailed gimbal deflection info: `fc.GetGimbalDeflectionX()` and `fc.GetGimbalDeflectionY()` report the average normalized deflection (in the range -1 to +1) of active, unlocked gimbals.  Note that rotated engines may cancel each other out.
* `fc.ChangePowerDraw(rateChange)` can be used to increase the amount of power the MASFlightComputer uses each second.  `fc.GetPowerDraw()` returns the current power demand of the MASFlightComputer.  This feature only works when `requiresPower` is true.
* The MASFlightComputer can now be configured to draw power by setting a `rate` in the MASFlightComputer MODULE field.  This value only applies when `requiresPower` is true.
* `fc.InitializePersistent(persistentName, value)` can be used to set a persistent variable to a specific value if the persistent does not already exist.  If the persistent exists, this function does nothing.
* `fc.CrewConscious(seatIdx)` returns 1 if the selected crew member is conscious.  It returns 0 if the Kerbal has blacked out due to g-forces.  Issue #225.
* A COLLIDER_EVENT will stop functioning if the current crew member is unconscious.  Issue #225.
* INT_LIGHT accepts a comma-delimited list of light names, allowing one prop to control multiple interior lights with different names.
* More props.

## Earlier Releases

* [Releases for KSP 1.6.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.6.x)
* [Releases for KSP 1.5.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.5.x)
* [Releases for KSP 1.4.x and earlier](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.4.x-and-older)

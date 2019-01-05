## Current Release

### MAS v0.91.0
For KSP 1.6.0, 2 Jan 2019.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Until there is an official release of FAR, **FAR is no longer supported in MAS**.  The existing functions in the `far` group will simply return 0, the same as if FAR was not installed.

#### ATTENTION IVA Prop Makers

The following methods have changed return values: `fc.AntennaPosition()`, `fc.CargoBayPosition()`, `fc.GearPosition()`, `fc.RadiatorPosition()`, `fc.SolarPanelPosition()`.

These methods now return a normalized position (a value between 0 and 1) indicating position.  0 indicates fully retracted (or not movable).  1 indicates fully extended.  Values between 0 and 1 provide the average location of the tracked object.  If you only care about whether a given component is moving, but not its position, use the related "Moving" functions (eg, `fc.GearMoving()`).

#### Fixes
* Updated MiniAVC.dll to 1.2.0.4 (although the DLL still reports 1.0.3.2).
* Module Manager warnings from malformed patches for DPAI_RPM and SCANsat were fixed, courtesy JohnnyOThan.
* Various CommNet functions (`fc.CommNetCanCommunicate()`, `fc.CommNetCanScience()` etc) now return 0 if there is no CommNet signal.
* Fixed the IMP Lat/Lon tape instantly snapping to position.

#### New Features
* Updated MoonSharp Lua interpreter to v2.0.0.
* Reordered the IMP/Globus selector switch to place VESSEL in the center position.

## Under Development

### MAS v0.92.0
For KSP 1.6.0, unreleased.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.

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

## Earlier Releases

* [Releases for KSP 1.5.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.5.x)
* [Releases for KSP 1.4.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.4.x)
* [Releases for KSP 1.3.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.3.x-and-older)

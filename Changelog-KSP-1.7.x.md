### MAS v1.0.1
For KSP 1.7.x, 27 July 2019

#### Known Issues
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### New Features
* New Props: ASET Aircraft temperature gauges (skin temp, interior temp, and engine temp) have been converted to MAS.  MAS_swRotary3_RCSMode allows controlling RCS rotation and translation functionality from a single control.
* [COLLIDER_ADVANCED](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent#collider_advanced) supports actions directly, allowing it to be used for non-MFD props.  For example, the prop MAS_IndADV_Touch_Throttle is an ASET Advanced Indicator that allows the throttle setting to be changed by clicking and dragging on the indicator bar.

---
### MAS v1.0.0
For KSP 1.7.x, 6 July 2019

#### Known Issues
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### New Features
* [COLLIDER_ADVANCED](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent#collider_advanced) supports actions directly, allowing it to be used for non-MFD props.  For example, the prop MAS_IndADV_Touch_Throttle is an ASET Advanced Indicator that allows the throttle setting to be changed by clicking and dragging on the indicator bar.

---
### MAS v0.98.0
For KSP 1.6.0-1.7.0, 27 May 2019.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.  This is a Scatterer issue that may have been fixed (untested).  Issue #263.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### New Features
* `fc.VesselDescription()` returns the vessel description entered in the editor.  Issue #266.
* `vtol.SetVerticalSpeed(speed)` allows setting the WBI VTOL Manager's Hover Mode vertical speed directly.
* [COLLIDER_ADVANCED](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent#collider_advanced) allows a collider to report where it was hit.  This feature currently supports touch screen MFDs, but a future update will allow it to be used to control props.  Issue #271.
* MAS_PAGE configurations now support [hitbox](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#hitboxes) nodes.  These nodes accept a coordinate and size, and they can trigger events when a click takes place within the hitbox, when the mouse is dragged within the hitbox, and/or when the mouse is released within the hitbox.  This feature supports touch screen MFDs.  Issue #271.
* `fc.CanSetSASMode(mode)` can be used to determine if a specified SAS mode is currently valid.
* `fc.GetCameraCanPan(index)`, `fc.GetCameraCanTilt(index)`, and `fc.GetCameraCanZoom(index)` indicate whether the selected camera is capable of panning, tilting, or zooming, respectively.

---
### MAS v0.97.0
For KSP 1.6.0-1.7.0, 27 April 2019.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.  This is a Scatterer issue that may have been fixed (untested).  Issue #263.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* Map View lines occasionally are visible in MFD Camera views.  Issue #238.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### Fixes
* NREs triggered when in an IVA that is no longer the active vessel after staging have been corrected.  Issue #269.
* Some potential NREs related to coroutines have been addressed.  Issue #270.

#### New Features
* When Galileo's Planet Pack is installed, the Globus instrument displays Gael instead of Kerbin (MFDs are not updated).  Map courtesy snakeru.  Issue #210.

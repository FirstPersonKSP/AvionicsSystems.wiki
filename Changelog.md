## Current Release

### MAS v0.12.0
For KSP 1.3.0 - KSP 1.3.1, released 27 January 2018.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* [LINE_STRING](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#line_string) segments occasionally appear as bowties.  In addition, the texture UV pattern repeats at a different rate on line segments that are a different length.  Both of these are Unity issues.

#### ATTENTION IVA Prop Makers
* The `realchute` module, [MASIRealChute](https://github.com/MOARdV/AvionicsSystems/wiki/MASIRealChute), will be renamed to `parachute` in v0.13.0.  Starting in v0.12.0, both `realchute` and `parachute` may be used.  However, with v0.13.0, `realchute` will no longer work.  Props should be updated before v0.13.0 by finding `realchute.` and replacing it with `parachute.`.
* Applying post-processing effects to a [MASCamera](https://github.com/MOARdV/AvionicsSystems/wiki/MASCamera) has changed.  Post-processing effects are now attached to the camera instead of the monitor.  See below in "New Features" for more information.

#### New Features
* `fc.CancelTimeWarp(instantCancel)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#fccanceltimewarp)) cancels time warp / auto warp.  `fc.SetWarp(warpRate, instantChange)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#fcsetwarpdouble-warprate-bool-instantchange)) sets the time warp rate.  `fc.WarpTo(UT)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#fcwarptodouble-ut)) warps to the specified UT.  Issue #103.
* Preliminary MAS-enabled MRK IVA is now included with MAS.  The MRK is a recent addition to [Commonwealth Rockets](https://forum.kerbalspaceprogram.com/index.php?/topic/164365-13-commonwealth-rockets-tea-powered-spaceflight-in-development/).
* `fc.CommNetSignalQuality()` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#fccommnetsignalquality)) returns a value between 0 and 4 representing the CommNet signal quality (none, red, orange, yellow, green).
* `fc.ColorTag(r, g, b)` and `fc.ColorTag(r, g, b, a)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#fccolortagdouble-red-double-green-double-blue)) compose a Formatted Rich Text [Color Tag](https://github.com/MOARdV/AvionicsSystems/wiki/Formatted-Rich-Text#color-tags-rrggbbaa) from the supplied variables.
* [MASThrustReverser](https://github.com/MOARdV/AvionicsSystems/wiki/MASThrustReverser) provides a way to identify engines that contain thrust reversers, allowing MAS to control the thrust reversers and report on their status.  The [MASIEngine](https://github.com/MOARdV/AvionicsSystems/wiki/MASIEngine) module provides methods to control the thrust reversers.  Issue #104.
* The [Crew Category](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#crew-category) functions have been substantially changed, which will require changes to prop configurations.  Issue #100.
* `fc.PlayAudio()` is now functional.  Issue #100.
* `transfer` ejection angle parameters and Oberth-effect transfer parameters are now implemented.  Issue #100, Issue #38.
* [MASCamera](https://github.com/MOARdV/AvionicsSystems/wiki/MASCamera) allows the FoV parameters to range between 1 and 179.  Issue #71.
* The MAS [Maneuver Planner](https://github.com/MOARdV/AvionicsSystems/wiki/MASITransfer#maneuver-planning-category) can generate maneuver nodes for a variety of basic operations (change Ap, change Pe, circularize, Hohmann transfer, etc) without the use of an external mod.  Issue #107.
* Stock parachute support has been improved - deployed parachutes no longer cause `parachute.DeploymentSafe()` to return 0 or -1, and `parachute.ToggleParachuteArmed()` will activate stock parachutes that are configured to deploy when safe.  Issue #108.
* The filter used to list the number of vessel targets can now be modified using `fc.SetTargetFilter(vesselType)`, `fc.ClearTargetFilter(vesselType)`, and `fc.ToggleTargetFilter(vesselType)`.  The current state of the filter can be queried with `fc.GetTargetFilter(vesselType)`.  All methods are in the [Target and Rendezvous Category](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy3#target-and-rendezvous-category).  Issue #109.
* The [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) monitor page node no longer apples post-processing effects.  Effects are now configured in the camera directly by adding one or more [MODE](https://github.com/MOARdV/AvionicsSystems/wiki/MASCamera#camera-modes) nodes to MASCamera.  Issue #71.
* [MASCamera](https://github.com/MOARdV/AvionicsSystems/wiki/MASCamera) allows the IVA maker to specify one or both of a pan transform name and a tilt transform name.  These fields allow MAS to move the camera's model in response to user pan and tilt changes.  Issue #71.
* [MASCamera](https://github.com/MOARdV/AvionicsSystems/wiki/MASCamera) now supports rate limits on Field of View, Pan, and Tilt, allowing the MASCamera to simulate mechanical limits.  Issue #57.
* All MAS part modules support localization in the VAB/SPH and flight right-click menus.  In addition, the MAS Settings menu in the Space Center scene also supports localization.  Currently, only English (en-us) is available.  Issue #111.
* [MASIEngine](https://github.com/MOARdV/AvionicsSystems/wiki/MASIEngine#aje-propellers-category) reports data from [Advanced Jet Engine](https://forum.kerbalspaceprogram.com/index.php?/topic/139868-131-advanced-jet-engine-v2100-january-13/) propeller engines, and allows adjusting RPM, mixture, and charger boost settings.  Issue #56.

#### Fixes
* MFD1 (older style) camera select controls (Prev/Next) work.
* MAS_BITMAP_FONTs work once more.  Issue #105.
* Closest approach computations when the target is a planet or moon, and the vessel enters its SoI, are now correct.  Issue #101.

## Under Development

### MAS v0.13.0
For KSP 1.4.0 - KSP 1.4.1, unreleased.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* [LINE_STRING](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#line_string) segments occasionally appear as bowties.  In addition, the texture UV pattern repeats at a different rate on line segments that are a different length.  Both of these are Unity issues.

#### ATTENTION IVA Prop Makers
* The `realchute` module, [MASIRealChute](https://github.com/MOARdV/AvionicsSystems/wiki/MASIRealChute), was renamed to `parachute` in v0.13.0.  Errors will occur if any props attempt to call `realchute`.  Issue #108.

#### New Features
* `fc.BodyIsMoon(id)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#fcbodyismoonobject-id)) returns 0 if the body orbits the sun, 1 if it is a moon of another body.  `fc.BodyParent(id)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#fcbodyparentobject-id)) returns the id of the parent of the selected body.  Issue #114.

#### Fixes
* Shaders and code updated for Unity 2017.1.3p1.  Issue #117.
* `fc.SIFormatValue()` guards against NaN and INF values.  Issue #90.

## Earlier Releases

### MAS v0.11.0
For KSP 1.3.0 - KSP 1.3.1, released 16 Dec 2017.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* [LINE_STRING](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#line_string) segments occasionally appear as bowties.  In addition, the texture UV pattern repeats at a different rate on line segments that are a different length.  Both of these are Unity issues.

#### New Features
* `fc.SetPersistentBlended(persistentName, value, maxChangePerSecond)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#fcsetpersistentblendedstring-persistentname-double-value-double-maxchangepersecond)) can be used to blend a numeric persistent value from one value to the next over a period of time.  Issue #10.
* [[Radio Navigation]] has been implemented, as has custom Waypoint navigtion.  Issue #11 and Issue #61.
* The [LINE_STRING](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#line_string) MASMonitor node displays a line string of two or more points with fully-configurable vertex positions, beginning and end colors, and beginning and end line widths.  A texture may be applied to create dotted-line effects.  In addition, a `rotation` variable can be used to rotate the entire line string as a single unit.  Issue #17.
* The [ELLIPSE](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#ellipse) MASMonitor nodes displays a line string ellipse or circle around an origin.  Line the LINE_STRING, above, the colors and widths may be changed at run-time, a texture may be applied to apply effects, and a `rotation` variable may be used to rotate it.  Issue #17.
* `missingTexture` on a [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) node in a monitor specifies the texture to use when a missing camera is selected, or the active camera is lost.  Issue #60.
* `fc.HeadingPrograde()` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#fcheadingprograde)) provides the heading of the surface prograde vector, as opposed to `fc.Heading()`, which reports the heading of the front of the vessel.  Issue #70.
* `fc.BodyTerrainHeight(id, latitude, longitude)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#fcbodyterrainheightobject-id-double-latitude-double-longitude)) and `fc.BodyTerrainSlope(id, latitude, longitude)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#fcbodyterrainslopeobject-id-double-latitude-double-longitude)) report the terrain altitude and terrain slope, respectively, at a given location on the selected body.  Issue #73.
* `fc.SlopeAngle()` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#fcslopeangle)) reports the slope of the ground beneath the vessel.
* The [RPM_MODULE](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#rpm_module) node in MASMonitor allows MAS to interact with modules written for RasterPropMonitor.  Issue #69.
* The landing prediction methods (altitude, latitude, longitude, and time) no longer require MechJeb to generate results. 
 They will still prefer MJ if it's available and active.  Issue #75.
* `fc.MaxTWR(useThrottleLimits)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#fcmaxtwrbool-usethrottlelimits)) now requires a `useThrottleLimits` parameter.  Issue #79.
* [GROUND_TRACK](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#ground_track) nodes in MASMonitor render the ground track of the vessel's orbit, as well as the current target's orbit and the orbit resulting from a maneuver.  Issue #81.
* [IMAGE](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#image) nodes in MASMonitor have more variable-controlled options (dynamic position, scale, UV tiling, and colors).  Issue #82.
* Documentation now includes a [Index of Functions](https://github.com/MOARdV/AvionicsSystems/wiki/Index-of-Functions) that lists all functions in MAS, with partial summaries and links to their full entries.  Issue #86.
* [MAS_PAGE](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#pages) supports custom actions bound to soft keys.  These custom actions are defined per-page.  In addition, each page may define an `onEntry` and `onExit` script which executes when the page is selected or de-selected, respectively.  Issue #89.
* Apply a numerically stable computation for maneuver node delta-V decomposition.  Issue #92.
* Multiple methods in the [Maneuver Node](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#maneuver-node-category) section to support post-maneuver SoI changes, burn times, and closest approach computations.  Issue #92.
* Retired the modified BDB Kane and Mk3-9 command pods, since they are woefully out of date.
* Updated the Yarbrough08 command pod with modernized MFDs.
* The `DYNAMIC_TEXTURE_SHIFT` MASComponent node has been removed.  A future release will incorporate its capabilities into `TEXTURE_SHIFT`.
* `fc.NormalizeAngle(double)`, `fc.NormalizeLongitutde(double)`, and `fc.NormalizePitch(double)` all may be used to normalize various angle measurements.
* `fc.BodySunLongitude(object id)` returns the longitude of the selected body that is directly below the sun (local noon).
* `fc.PeriodCount(double period, double countTo)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#fcperiodcountdouble-period-double-countto)) provides an integer counter from 0 to (countTo - 1) that advances by 1 every 1/period seconds.
* [Named Colors](https://github.com/MOARdV/AvionicsSystems/wiki/Named-Colors) now include the XKCD color table, as well as some KSP-specific named colors.
* `fc.BodyMoonCount(id)` returns the number of moons orbiting the selected body.
* `fc.SetTargetVessel(id)` sets target to the vessel indexed by 'id'.
* `fc.TargetVesselDistance(id)` and `fc.TargetVesselName(id)` report the distance and name of the vessel indexed by 'id'.
* `fc.PitchActivePrograde()` and `fc.YawActivePrograde()` return the vessel's yaw and pitch relative to the current SAS mode prograde (orbit, surface, or target).
* `fc.PitchSAS()` and `fc.YawSAS()` return the pitch and yaw from the current selected SAS mode.  If SAS is disabled, or set to Stability Assist, returns 0.
* `fc.PitchWaypoint()` and `fc.YawWaypoint()` return the pitch and yaw to the current waypoint.  If there is no active waypoint, returns 0.
* `fc.BodyBiome(id, lat, long)` returns the biome name at the specified location of the selected body.
* [ANIMATION](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent#animation) and [ANIMATION_PLAYER](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent#animation_player) MASComponent nodes support playing animations on the part the IVA is in, in addition to the prop that MASComponent is installed on.
* [%MAP_ICON%](https://github.com/MOARdV/AvionicsSystems/wiki/Keyword#map_icon) can be used to select the Map View texture atlas, which contains the icons for ships and orbital nodes that are displayed in map view.  Icons may be selected using `fc.MapIconU(iconId)` and `fc.MapIconV(iconId)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#fcmapiconudouble-iconid)) in the texture's `shiftUV` configuration.  Issue #97.

#### Fixes
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes detect when the active camera is lost (through staging, for instance), and they now revert to the `missingTexture`, if provided, or blank display.  Issue #60.
* [NAVBALL](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#navball) nodes render once again.  Issue #77.
* [HORIZONTAL_BAR](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#horizontal_bar) and [VERTICAL_BAR](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#vertical_bar) no longer fail to function if their optional border lines are not used.  Issue #78.
* `fc.GetRCSActive()`([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy2#fcgetrcsactive)) returns 1 only if an RCS thruster is actively firing, not just armed.  Issue #80.
* Radial In and Radial Out have been swapped so that the reported mode matches the mode KSP shows.
* [HORIZONTAL_BAR](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#horizontal_bar) and [VERTICAL_BAR](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#vertical_bar) borders have been fixed (previously, only the bottom line of the border was displayed).
* `fc.BodyIsHome(id)` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#fcbodyishomeobject-id)) returns 1 if the selected body is "Home", as defined in the KSP Planetarium.  Using the id -1 will report if the current vessel is orbiting home.
* `fc.CommNetLatitude()` and `fc.CommNetLongitude()` ([see](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy#fccommnetlatitude)) return the latitude and longitude of the active CommNet relay endpoint.  If there is no connection home, both return 0.  Issue #110.


### MAS v0.10.0
For KSP 1.3.0 - KSP 1.3.1, released 5 Nov 2017.

#### Known Issues
* CAMERA nodes display artifacts when the Scatterer mod is installed.
* CAMERA nodes do not update correctly when a part containing a camera is removed during flight (either staging or undocking).
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.

#### New Features
* [IMAGE](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#image) nodes in a MASMonitor page may now be rotated by a variable.  The rotation defaults around the center of the image, but the rotation anchor point may be offset.
* [MASContextMenu](https://github.com/MOARdV/AvionicsSystems/wiki/MASContextMenu) has been added.  This is a part module that can allow MAS actions to be triggered from the context menu (right-click menu) of a part as well as from an action group.

#### Fixes
* The font rendering system for TEXT nodes in a MASMonitor page has been substantially improved.


### Pre-MAS v0.10.0
Various development builds.
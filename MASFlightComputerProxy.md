# MASFlightComputerProxy.cs

## Contents

* [Unassigned Region](#unassigned-region-category)
* [Abort](#abort-category)
* [Action Groups](#action-groups-category)
* [Altitudes](#altitudes-category)
* [Atmosphere](#atmosphere-category)
* [Body](#body-category)
* [Brakes](#brakes-category)
* [Cameras](#cameras-category)
* [CommNet](#commnet-category)
* [Control Input State](#control-input-state-category)
* [Crew](#crew-category)
* [Docking](#docking-category)
* [Engine](#engine-category)
* [Flight Status](#flight-status-category)
* [Gear](#gear-category)
* [Life Support](#life-support-category)
* [Lights](#lights-category)
* [Maneuver Node](#maneuver-node-category)
* [Mass](#mass-category)
* [Math](#math-category)
* [Meta](#meta-category)
* [Orbit Parameters](#orbit-parameters-category)
* [Orientation](#orientation-category)
* [Periodic Variables](#periodic-variables-category)
* [Persistent Vars](#persistent-vars-category)
* [Position](#position-category)
* [Power Production](#power-production-category)
* [Radar](#radar-category)
* [Random](#random-category)
* [RCS](#rcs-category)
* [Reaction Wheels](#reaction-wheels-category)
* [Resources](#resources-category)
* [SAS](#sas-category)
* [Speed, Velocity, and Acceleration](#speed-velocity-and-acceleration-category)
* [Staging](#staging-category)
* [Target and Rendezvous](#target-and-rendezvous-category)
* [Thermal](#thermal-category)
* [Time](#time-category)
* [Vessel Info](#vessel-info-category)


 The `fc` group contains the core interface between KSP, Avionics
 Systems, and props in an IVA.  It consists of many 'variable' functions
 that can be used to get information as well as numerous 'action' functions
 that are used to do things.

 *NOTE:* If a variable listed below includes an entry for 'Required Mod(s)',
 then the mod listed (or any of the mods, if more than one) must be installed
 for that particular feature to work.
 

***
## Unassigned Region Category


 Variables that have not been assigned to a different category are
 dumped in this region until I figured out where to put them.
 

### fc.Between(double value, double lowerBound, double upperBound)

* `value`: The value to test.
* `lowerBound`: The lower bound of the range to test.
* `upperBound`: The upper bound of the range to test.

**Returns**: 1 if `value` is between `lowerBound` and `upperBound`, 0 otherwise.


 Returns 1 if `value` is at least equal to `lowerBound` and not greater
 than `upperBound`.  Returns 0 otherwise.
 

### fc.Remap(double value, double bound1, double bound2, double map1, double map2)

* `value`: An input number
* `bound1`: One of the two bounds of the source range.
* `bound2`: The other bound of the source range.
* `map1`: The first value of the destination range.
* `map2`: The second value of the destination range.


 Remaps `value` from the range [`bound1`, `bound2`] to the range
 [`map1`, `map2`].

 The order of the bound and map parameters will be interpreted
 correctly.  For instance, `fc.Remap(var, 1, 0, 0, 1)` will
 have the same effect as `1 - var`.
 

### fc.Vector2(double x, double y)

* `x`: The X parameter of the vector
* `y`: The Y parameter of the vector

**Returns**: An object that represents a two-element vector.


 Returns a Vector2 proxy object initialized to the specified parameters.
 

***
## Abort Category


 The Abort action and the GetAbort query belong in this category.
 

### fc.Abort()

**Returns**: 1 (abort is always a SET, not a toggle).


 Trigger the Abort action group.
 

### fc.GetAbort()


 Returns 1 if the Abort action has been triggered.
 

***
## Action Groups Category


 Variables and actions related to player-configured action groups are in this
 category.
 

### fc.ActionGroupHasActions(double groupID)

* `groupID`: A number between 0 and 9 (inclusive).

**Returns**: 1 if there are actions for this action group, 0 otherwise.


 Returns 1 if there is at least one action associated with the action
 group.  0 otherwise, or if an invalid action group is specified.
 

### fc.GetActionGroup(double groupID)

* `groupID`: A number between 0 and 9 (inclusive)

**Returns**: 1 if active, 0 if inactive


 Get the current state of the specified action group.
 

### fc.SetActionGroup(double groupID, bool active)

* `groupID`: A number between 0 and 9 (inclusive)
* `active`: true or false to set the state.


 Set the specified action group to the requested state.
 

### fc.ToggleActionGroup(double groupID)

* `groupID`: A number between 0 and 9 (inclusive)


 Toggle the action group.
 

***
## Altitudes Category


 Variables relating to the current vessel's altitude are found in this category.
 

### fc.Altitude()


 Returns the vessel's altitude above the datum (sea level where
 applicable), in meters.
 

### fc.AltitudeAtmospheric()


 Returns altitude above datum (or sea level) for vessels in an
 atmosphere.  Returns 0 otherwise.  Altitude in meters.
 

### fc.AltitudeBottom()


 Returns the distance from the lowest point of the craft to the
 surface of the planet.  Ocean is treated as surface for this
 purpose.  Precision reporting sets in at 500m (above 500m it
 reports the same as AltitudeTerrain(false)).  Distance in
 meters.
 

### fc.AltitudeTerrain(bool ignoreOcean)

* `ignoreOcean`: When false, returns height above sea level
 when over the ocean; when true, always returns ground height.

**Returns**: Altitude above the terrain in meters.


 Returns the height above the ground, optionally treating the ocean
 surface as ground.  Altitude in meters.
 

### fc.TerrainHeight()


 Returns the terrain height relative to the planet's datum (sea
 level or equivalent).  Height in meters.
 

***
## Atmosphere Category


 Atmosphere and airflow variables are found in this category.
 

### fc.AtmosphereDepth()


 Returns the atmospheric depth as reported by the KSP atmosphere
 gauge, a number ranging between 0 and 1.
 

### fc.AtmosphereTop()


 Returns the altitude of the top of atmosphere, or 0 if there is no
 atmo.  Altitude in meters.
 

### fc.AtmosphericDensity()


 Returns the atmospheric density.
 

### fc.DynamicPressure()

**Returns**: Dynamic pressure in kPa.


 Returns the current dynamic pressure on the vessel in kPa.  If FAR
 is installed, this variable uses FAR's computation instead.
 

### fc.HasAtmosphere()

**Returns**: 1 if there is an atmosphere, 0 otherwise.


 Returns 1 if the body the vessel is orbiting has an atmosphere.
 

### fc.StaticPressureAtm()


 Returns the static atmospheric pressure in standard atmospheres.
 

### fc.StaticPressureKPa()

**Returns**: Static pressure in kPa.


 Returns the static atmospheric pressure in kiloPascals.
 

***
## Body Category


 Information about the Celestial Bodies may be fetched using the
 methods in this category.

 Most of these methods function in one of two ways: by name or
 by number.  By name means using the name of the body to select
 it (eg, `fc.BodyMass("Jool")`).  However, since strings are
 slightly slower than numbers for lookups, these methods will
 accept numbers.  The number for a world can be fetched using
 `fc.BodyIndex`, or one of two special values may be used:

 * -1: Return information about the body the vessel is currently
 orbiting.
 * -2: Return information about the body currently being targeted.

 Obviously, if no body is being targted, no data will be returned
 when -2 is used.
 

### fc.SelectBody(object id)

* `id`: A string or number identifying the celestial body.


 Private method to map a string or number to a CelestialBody.
 

### fc.BodyArea(object id)

* `id`: The name or index of the body of interest.

**Returns**: Surface area of the planet in m^2.


 Returns the surface area of the selected body.
 

### fc.BodyAtmosphereTop(object id)

* `id`: The name or index of the body of interest.

**Returns**: The altitude of the top of the atmosphere, in meters, or 0.


 Returns the altitude of the top of the selected body's
 atmosphere.  If the body does not have an atmosphere, or
 an invalid body is selected, 0 is returned.
 

### fc.BodyEscapeVelocity(object id)

* `id`: The name or index of the body of interest.

**Returns**: Escape velocity in m/s, or 0 if the body was invalid.


 Returns the escape velocity of the body.
 

### fc.BodyGeeASL(object id)

* `id`: The name or index of the body of interest.

**Returns**: Acceleration in G's, or 0 if the body was invalid.


 Returns the acceleration from gravity as the surface
 for the selected body.
 

### fc.BodyGM(object id)

* `id`: The name or index of the body of interest.

**Returns**: GM in m^3/s^2, or 0 if the body is invalid.


 Returns the standard gravitational parameter of the body.
 

### fc.BodyHasAtmosphere(object id)

* `id`: The name or index of the body of interest.

**Returns**: 1 if the body has an atmosphere, 0 if it does not, or an invalid body was selected.


 Indicates if the selected body has an atmosphere.
 

### fc.BodyHasOxygen(object id)

* `id`: The name or index of the body of interest.

**Returns**: 1 if the body has an atmosphere that contains oxygen, 0 if it does not, or an invalid body was selected.


 Indicates if the selected body's atmosphere has oxygen.
 

### fc.BodyIndex(object id)

* `bodyName`: The name of the body, eg. `"Kerbin"` or one of the indices (including -1 and -2).

**Returns**: An index from 0 to (number of Celestial Bodies - 1), or -1 if the named body was not found.


 Returns the numeric identifier for the named body.  If the name is invalid
 (no such body exists), returns -1.  May also use the index, which is useful
 for -1 and -2.
 

### fc.BodyMass(object id)

* `id`: The name or index of the body of interest.

**Returns**: Mass in kg.


 Returns the mass of the requested body.
 

### fc.BodyName(object id)

* `id`: The name or index of the body of interest.

**Returns**: The name of the body, or an empty string if invalid.


 Returns the name of the requested body.  While this method can be used
 with a name for its parameter, that is kind of pointless.
 

### fc.BodyNumMoons(object id)

* `id`: The name or index of the body of interest.

**Returns**: The number of moons, or 0 if an invalid value was provided.


 Returns the number of worlds orbiting the selected body.  If the body
 is a planet, this is the number of moons.  If the body is the Sun, this
 number is the number of planets.
 

### fc.BodyRadius(object id)

* `id`: The name or index of the body of interest.

**Returns**: Radius in meters, or 0 if the body is invalid.


 Returns the radius of the selected body.
 

### fc.BodyRotationPeriod(object id)

* `id`: The name or index of the body of interest.

**Returns**: Rotation period in seconds, or 0.


 Returns the rotation period of the body.  If the body does not
 rotate, 0 is returned.
 

### fc.BodySoI(object id)

* `id`: The name or index of the body of interest.

**Returns**: SoI in meters


 Returns the radius of the body's Sphere of Influence.
 

### fc.BodySurfaceTemp(object id, bool useKelvin)

* `id`: The name or index of the body of interest.
* `useKelvin`: If true, temperature is in Kelvin; if false, temperature is in Celsius.

**Returns**: Surface temperature in K or C; 0 if the selected object was invalid


 Returns the temperature of the body at sea level.
 

### fc.BodySyncOrbitSMA(object id)

* `id`: The name or index of the body of interest.

**Returns**: SMA in meters, or 0 if the body is invalid, or the synchronous orbit
 is out side the body's SoI.


 Returns the semi-major axis of a synchronous orbit with the selected body.
 When a vessel's SMA matches the sync orbit SMA, a craft is in a synchronous
 orbit.
 

### fc.BodySyncOrbitVelocity(object id)

* `id`: The name or index of the body of interest.

**Returns**: Velocity in m/s, or 0 if there is no synchronous orbit.


 Returns the speed of a synchronous orbit.  Provided an orbit is
 perfectly circular, an orbit that has this velocity will be
 synchronous.
 

***
## Brakes Category


 Variables related to a vessel's brakes are in this category.
 

### fc.BrakesHasActions()


 Returns 1 if the brakes action group has at least one action assigned to it.
 

### fc.GetBrakes()


 Returns the current state of the Brakes action group
 

### fc.SetBrakes(bool active)


 Set the brakes to the specified state.
 

### fc.ToggleBrakes()


 Toggle the state of the brakes.
 

***
## Cameras Category


 The methods in this section are focused around controlling external
 cameras installed on the vessel.  They provide an interface between
 the MASCamera part module and CAMERA nodes in a monitor page.
 

### fc.CameraCount()

**Returns**: The number of valid MASCamera modules installed on this vessel.


 Returns a count of the valid MASCamera modules found on this vessel.
 

### fc.GetCameraName(double index)

* `index`: A number between 0 and `fc.CameraCount()` - 1.

**Returns**: The name of the camera, or an empty string.


 Returns the name of the camera selected by `index`, or an empty string
 if the index is invalid.
 

***
## CommNet Category


 Variables related to CommNet connectivity are in this category.
 

### fc.AntennaCount()

**Returns**: The number of deployable antennae on the vessel.


 Returns the number of antennae on the vessel.
 

### fc.AntennaDamaged()

**Returns**: 1 if all antennae are damaged; 0 otherwise.


 Returns 1 if all antennae are damaged.
 

### fc.AntennaDeployable()

**Returns**: 1 if any antenna is retracted and available to deploy; 0 otherwise.


 Returns 1 if at least one antenna may be deployed.
 

### fc.AntennaMoving()

**Returns**: 1 if any antenna is moving (deploying or retracting).


 Returns 1 if at least one antenna is moving.
 

### fc.AntennaPosition()

**Returns**: Antenna Position (a number between 0 and 4); 1 if no antennae are installed.


 Returns a number representing deployable antenna position:

 * 0 = Broken
 * 1 = Retracted
 * 2 = Retracting
 * 3 = Extending
 * 4 = Extended

 If there are multiple antennae, the first non-broken antenna's state
 is reported; if all antennae are broken, the state will be 0.
 

### fc.AntennaRetractable()

**Returns**: 1 if a antenna is deployed, and it may be retracted; 0 otherwise.


 Returns 1 if at least one antenna is retractable.
 

### fc.CommNetCanCommunicate()

**Returns**: 1 if the vessel can communicate, 0 otherwise.


 Reports if the vessel can communicate.
 

### fc.CommNetCanScience()

**Returns**: 1 if the vessel can transmit science, 0 otherwise.


 Reports if the vessel can transmit science.
 

### fc.CommNetConnected()

**Returns**: 1 if the vessel is connected, 0 otherwise.


 Reports if the vessel is connected to CommNet.
 

### fc.CommNetConnectedHome()

**Returns**: 1 if the vessel can talk to home, 0 otherwise.


 Reports if the vessel has a connection home.
 

### fc.CommNetControlState()

**Returns**: A value between -1 and +2


 Returns the current control state of the vessel:

 * 2: Full Kerbal control
 * 1: Partial Kerbal control
 * 0: No Kerbal control
 * -1: Other control state
 

### fc.CommNetEndpoint()

**Returns**: The name of the endpoint.


 Returns the name of the endpoint of the CommNet connection.
 

### fc.CommNetSignalDelay()

**Returns**: Delay in seconds.


 Returns the signal delay between the vessel and its CommNet endpoint.
 

### fc.CommNetSignalStrength()

**Returns**: A value between 0 (no signal) and 1 (maximum signal strength).


 Returns the signal strength of the CommNet signal.
 

### fc.ToggleAntenna()

**Returns**: 1 if any antennas were toggled, 0 otherwise


 Deploys / undeploys antennae.
 

***
## Control Input State Category


 Variables and actions related to the controls (roll / pitch / yaw / translation)
 are in this category.
 

### fc.ControlNeutral()


 Returns 1 when roll/translation controls are near neutral.
 

### fc.StickPitch()


 Returns the current pitch control state.
 

### fc.StickRoll()


 Returns the current roll control state.
 

### fc.StickTranslationX()

**Returns**: A value between -1 (full left) and +1 (full right).


 Returns the current X translation state.  Note that this value is the direction
 the thrust is firing, not the direction the vessel will move.
 

### fc.StickTranslationY()

**Returns**: A value between -1 (full top) and +1 (full bottom).


 Returns the current Y translation state.  Note that this value is the direction
 the thrust is firing, not the direction the vessel will move.
 

### fc.StickTranslationZ()

**Returns**: A value between -1 (full aft) and +1 (full forward).


 Returns the current Z translation state.  Note that this value is the direction
 the thrust is firing, not the direction the vessel will move.
 

### fc.StickTrimPitch()

**Returns**: Trim setting, between -1 and +1


 Returns the current pitch trim setting.
 

### fc.StickTrimRoll()

**Returns**: Trim setting, between -1 and +1


 Returns the current roll trim setting.
 

### fc.StickTrimYaw()

**Returns**: Trim setting, between -1 and +1


 Returns the current yaw trim setting.
 

### fc.StickYaw()


 Returns the current yaw control state.
 

***
## Crew Category


 The Crew category provides information about the crew aboard the vessel.

 Most functions in this category require two parameters: `localSeat` and
 `seatNumber`.

 `localSeat` is a boolean.  When it is true, the only seats
 that are considered for the function are the seats local to the current
 pod.  When it is false, all seats on the vessel are considered.

 `seatNumber` is a 0-based index to select which seat is being queried.
 For local seats, this
 means that a 3-seat pod has valid seat numbers 0, 1, and 2.  A single-seat
 pod as a valid seat number 0.  When `localSeat` is false, this means that
 any number between 0 and fc.NumberSeats(false) - 1 may be used.
 

### fc.CrewBadS(bool localSeat, double seatNumber)

* `localSeat`: When `true`, only seats in the current IVA pod are considered;
 when `false`, all seats in the current vessel are considered.
* `seatNumber`: The index of the seat to check.  Indices start at 0.

**Returns**: 1 or 0 (see summary)


 **INCOMPLETE:** Full-vessel crew information (`localSeat` = false)
 is not yet implemented.

 Returns 1 if the crew in `seatNumber` has the 'BadS' trait.  Returns 0 if
 `seatNumber` is invalid or there is no crew in that seat, or the crew does
 not possess the 'BadS' trait.
 

### fc.CrewExperience(bool localSeat, double seatNumber)

* `localSeat`: When `true`, only seats in the current IVA pod are considered;
 when `false`, all seats in the current vessel are considered.
* `seatNumber`: The index of the seat to check.  Indices start at 0.

**Returns**: A number 0 or higher; 0 if the requested seat is invalid or empty.


 **INCOMPLETE:** Full-vessel crew information (`localSeat` = false)
 is not yet implemented.

 Returns the number of experience points for the selected crew member.
 

### fc.CrewLevel(bool localSeat, double seatNumber)

* `localSeat`: When `true`, only seats in the current IVA pod are considered;
 when `false`, all seats in the current vessel are considered.
* `seatNumber`: The index of the seat to check.  Indices start at 0.

**Returns**: A number 0-5; 0 if the requested seat is invalid or empty.


 **INCOMPLETE:** Full-vessel crew information (`localSeat` = false)
 is not yet implemented.

 Returns the experience level of the selected crew member.
 

### fc.CrewName(bool localSeat, double seatNumber)

* `localSeat`: When `true`, only seats in the current IVA pod are considered;
 when `false`, all seats in the current vessel are considered.
* `seatNumber`: The index of the seat to check.  Indices start at 0.

**Returns**: The crew name, or an empty string if there is no crew in the
 given seat.


 **INCOMPLETE:** Full-vessel crew information (`localSeat` = false)
 is not yet implemented.

 Returns the name of the crew member seated in `seatNumber`.  If
 the number is invalid, or no Kerbal is in the seat, returns an
 empty string.
 

### fc.CrewPanic(bool localSeat, double seatNumber)

* `localSeat`: When `true`, only seats in the current IVA pod are considered;
 when `false`, all seats in the current vessel are considered.
* `seatNumber`: The index of the seat to check.  Indices start at 0.

**Returns**: A number between 0 and 1; 0 if the requested seat is invalid or empty.


 **INCOMPLETE:** Full-vessel crew information (`localSeat` = false)
 is not yet implemented.

 Returns the 'PANIC' level of the selected crew member.
 

### fc.CrewStupidity(bool localSeat, double seatNumber)

* `localSeat`: When `true`, only seats in the current IVA pod are considered;
 when `false`, all seats in the current vessel are considered.
* `seatNumber`: The index of the seat to check.  Indices start at 0.

**Returns**: A number between 0 and 1; 0 if the requested seat is invalid or empty.


 **INCOMPLETE:** Full-vessel crew information (`localSeat` = false)
 is not yet implemented.

 Returns the stupidity rating of the selected crew member.
 

### fc.CrewTitle(bool localSeat, double seatNumber)

* `localSeat`: When `true`, only seats in the current IVA pod are considered;
 when `false`, all seats in the current vessel are considered.
* `seatNumber`: The index of the seat to check.  Indices start at 0.

**Returns**: The name of the job title, or an empty string if `seatNumber` is invalid or
 unoccupied.


 **INCOMPLETE:** Full-vessel crew information (`localSeat` = false)
 is not yet implemented.

 Returns the job title of the selected crew member.
 

### fc.CrewWhee(bool localSeat, double seatNumber)

* `localSeat`: When `true`, only seats in the current IVA pod are considered;
 when `false`, all seats in the current vessel are considered.
* `seatNumber`: The index of the seat to check.  Indices start at 0.

**Returns**: A number between 0 and 1; 0 if the requested seat is invalid or empty.


 **INCOMPLETE:** Full-vessel crew information (`localSeat` = false)
 is not yet implemented.

 Returns the 'WHEE' level of the selected crew member.
 

### fc.NumberSeats(bool localSeat)

* `localSeat`: When `true`, the number of seats in the current IVA pod is returned;
 when `false`, the total number of seats in the current vessel is returned.

**Returns**: The selected number of seats (1 or more).


 **INCOMPLETE:** Full-vessel crew information (`localSeat` = false)
 is not yet implemented.

 Returns the number of seats in the current IVA pod or the overall
 vessel, depending on whether `localSeat` is true or false.
 

### fc.SeatExists(bool localSeat, double seatNumber)

* `localSeat`: When `true`, only seats in the current IVA pod are considered;
 when `false`, all seats in the current vessel are considered.
* `seatNumber`: The index of the seat to check.  Indices start at 0.

**Returns**: 1 if `seatNumber` is a valid seat; 0 otherwise.


 **INCOMPLETE:** Full-vessel crew information (`localSeat` = false)
 is not yet implemented.

 Returns 1 if the `seatNumber` refers to a valid seat index.  0 otherwise.
 

### fc.SeatOccupied(bool localSeat, double seatNumber)

* `localSeat`: When `true`, only seats in the current IVA pod are considered;
 when `false`, all seats in the current vessel are considered.
* `seatNumber`: The index of the seat to check.  Indices start at 0.

**Returns**: 1 if `seatNumber` is a valid seat; 0 otherwise.


 **INCOMPLETE:** Full-vessel crew information (`localSeat` = false)
 is not yet implemented.

 Indicates whether a given seat is occupied by a Kerbal.  Returns 1 when `seatNumber` is
 valid and there is a Kerbal in the given seat, and returns 0 in all other instances.
 

***
## Docking Category


 Docking control and status are in the Docking category.

 Many of these methods use the concept of "Primary Docking Port".
 The primary docking port is defined as the first or only docking
 port found on the vessel.  These features are primarily centered
 around CTV / OTV type spacecraft where there is a single dock,
 not space stations or large craft with many docks.
 

### fc.Docked()


 Return 1 if the dock is attached to something (either in-flight
 docking or attached in the VAB); return 0 otherwise.
 

### fc.DockReady()


 Return 1 if the dock is ready; return 0 otherwise.
 

### fc.GetDockIsReference()


 Returns 1 if the primary docking port on the vessel is the current reference transform.

 Returns 0 if the primary docking port is not the reference transform, or if there is no docking port,
 or if a docking port other than the primary port is the reference transform.
 

### fc.GetPodIsReference()


 Returns 1 if the current IVA pod is the reference transform.  Returns 0 otherwise.
 

### fc.SetDockToReference()


 Set the primary docking port to be the reference transform.
 

### fc.SetPodToReference()


 Set the current IVA pod to be the reference transform.
 

### fc.Undock()

**Returns**: If the active dock undocked from something.


 Undock / detach (if pre-attached) the active docking node.
 

***
## Engine Category


 Engine status and control methods are in the Engine category.
 

### fc.CurrentFuelFlow()


 Returns the current fuel flow in grams/second
 

### fc.CurrentGimbal()

**Returns**: Gimbal limit in degrees.


 Returns the current maximum deflection of any active gimbals,
 accounting for gimbal limits.
 

### fc.CurrentIsp()

**Returns**: The current Isp.


 Return the current specific impulse in seconds.
 

### fc.CurrentThrust(bool useThrottleLimits)

**Returns**: Thrust output, ranging from 0 to 1.


 Returns the current thrust output, from 0.0 to 1.0.
 

### fc.CurrentThrustkN()


 Returns the current thrust in kiloNewtons
 

### fc.CurrentTWR()


 Returns the current thrust-to-weight ratio.
 

### fc.DeltaV()

**Returns**: Remaining delta-V in m/s.

**Required Mod(s)**: MechJeb


 If MechJeb is installed, returns the total delta-V remaining for the vessel.

 Otherwise, 0 is returned.
 

### fc.DeltaVStage()

**Returns**: Remaining delta-V for this stage in m/s.

**Required Mod(s)**: MechJeb


 If MechJeb is installed, returns the total delta-V remaining for the current stage.

 Otherwise, 0 is returned.
 

### fc.EngineCountActive()


 Returns a count of the total number of engines that are active.
 

### fc.EngineCountTotal()


 Returns a count of the total number of engines tracked.  This
 count includes engines that have not staged.
 

### fc.EngineFlameout()


 Returns 1 if any active engines are in a flameout condition.
 

### fc.GetEnginesEnabled()


 Returns 1 if at least one engine is enabled.
 

### fc.GetGimbalsLocked()


 Returns 1 if at least one active gimbal is locked.
 

### fc.GetThrottle()


 Returns the current main throttle setting, from 0.0 to 1.0.
 

### fc.MaxFuelFlow()


 Returns the maximum fuel flow in grams/second
 

### fc.MaxIsp()


 Returns the maximum specific impulse in seconds.
 

### fc.MaxThrustkN(bool useThrottleLimits)

* `useThrottleLimits`: Apply throttle limits?


 Returns the maximum thrust in kN for the current altitude.
 

### fc.MaxTWR()


 Returns the maximum thrust-to-weight ratio.
 

### fc.SetThrottle(double throttlePercentage)

* `throttlePercentage`: Throttle setting, between 0 and 1.

**Returns**: The new throttle setting.


 Set the throttle.  May be set to any value between 0 and 1.  Values outside
 that range are clamped to [0, 1].
 

### fc.ToggleEnginesEnabled()

**Returns**: 1 if engines are now enabled, 0 if they are disabled.


 Turns on/off engines for the current stage
 

### fc.ToggleGimbalLock()

**Returns**: 1 if the gimbals are now locked, 0 if they are unlocked.


 Toggles gimbal lock on/off for the current stage.
 

***
## Flight Status Category


 Flight status variables are in this category.
 

### fc.VesselLanded()


 Returns 1 if the vessel is in a landed state (LANDED, SPLASHED,
 or PRELAUNCH); 0 otherwise
 

### fc.VesselFlying()


 Returns 1 if the vessel is in a flying state (FLYING, SUB_ORBITAL,
 ORBITING, ESCAPING, DOCKED).
 

### fc.VesselSituation()

**Returns**: A number between 0 and 7 (inclusive).


 Returns the vessel's situation, based on the KSP variable:

 * 0 - LANDED
 * 1 - SPLASHED
 * 2 - PRELAUNCH
 * 3 - FLYING
 * 4 - SUB_ORBITAL
 * 5 - ORBITING
 * 6 - ESCAPING
 * 7 - DOCKED
 

***
## Gear Category


 Variables and control methods for the Gear action group are in this
 category.
 

### fc.GearHasActions()


 Returns 1 if there are actions assigned to the landing gear AG.
 

### fc.GetGear()


 Returns 1 if the landing gear action group is active.
 

### fc.SetGear(bool active)


 Set the landing gear action group to the specified state.
 

### fc.ToggleGear()


 Toggle the landing gear action group
 

***
## Life Support Category


 The Life Support region provides specialized functionality for interfacing with
 the MASClimateControl cabin temperature system.
 

### fc.ClimateControlLoad()

**Returns**: A value between 0 and 1.


 When the MASClimateControl module is installed, returns the current load on
 the heating / cooling system as a percentage (from 0 to 1).  If the module is
 off, or it is not installed, this method returns 0.
 

### fc.GetClimateControl()

**Returns**: 1 if MASClimateControl is installed and active, 0 otherwise.


 Returns 1 if the MASClimateControl module is installed in this pod, and it
 is enabled.  Returns 0 otherwise.
 

### fc.ToggleClimateControl()


 Toggle the MASClimateControl module on or off.
 

***
## Lights Category


 The Lights action group can be controlled and queried through this category.
 

### fc.LightsHasActions()


 Returns 1 if the Lights action group has at least one action assigned to it.
 

### fc.GetLights()


 Returns 1 if the Lights action group is active.
 

### fc.SetLights(bool active)


 Set the state of the lights action group.
 

### fc.ToggleLights()


 Toggle the lights action group.
 

***
## Maneuver Node Category


 Methods for querying and controlling maneuver nodes are in this category.
 

### fc.AddManeuverNode(double progradedV, double normaldV, double radialdV, double timeUT)

* `progradedV`: ΔV in the prograde direction at the time of the maneuver, in m/s.
* `normaldV`: ΔV in the normal direction at the time of the maneuver, in m/s.
* `radialdV`: ΔV in the radial direction at the time of the maneuver, in m/s.
* `timeUT`: UT to schedule the maneuver, in seconds.


 **UNTESTED**

 Replace any scheduled maneuver nodes with this maneuver node.
 

### fc.ClearManeuverNode()

**Returns**: 1 if any nodes were cleared, 0 if no nodes were cleared.


 Clear all scheduled maneuver nodes.
 

### fc.ManeuverNodeAp()

**Returns**: New Ap in meters, or 0 if no node is scheduled.


 Returns the apoapsis of the orbit that results from the scheduled maneuver.
 

### fc.ManeuverNodeDV()

**Returns**: ΔV in m/s, or 0 if no node is scheduled.


 Delta-V of the next scheduled node.
 

### fc.ManeuverNodeDVNormal()

**Returns**: ΔV in m/s; negative values indicate anti-normal.


 The normal component of the next scheduled maneuver.
 

### fc.ManeuverNodeDVPrograde()

**Returns**: ΔV in m/s; negative values indicate retrograde.


 The prograde component of the next scheduled maneuver.
 

### fc.ManeuverNodeDVRadial()

**Returns**: ΔV in m/s; negative values indicate anti-radial.


 The radial component of the next scheduled maneuver.
 

### fc.ManeuverNodeEcc()

**Returns**: New eccentricity, or 0 if no node is scheduled.


 Returns the eccentricity of the orbit that results from the scheduled maneuver.
 

### fc.ManeuverNodeExists()


 Returns 1 if there is a valid maneuver node; 0 otherwise
 

### fc.ManeuverNodeInc()

**Returns**: New inclination in degrees, or 0 if no node is scheduled.


 Returns the inclination of the orbit that results from the scheduled maneuver.
 

### fc.ManeuverNodePe()

**Returns**: New Pe in meters, or 0 if no node is scheduled.


 Returns the periapsis of the orbit that results from the scheduled maneuver.
 

### fc.ManeuverNodeRelativeInclination()

**Returns**: New relative inclination in degrees, or 0 if there is no maneuver node,
 no target, or the target orbits a different body.


 Returns the relative inclination of the target that will result from the
 scheduled maneuver.
 

### fc.ManeuverNodeTime()


 Returns time in seconds until the maneuver node; 0 if no node is
 valid.
 

***
## Mass Category


 Vessel mass may be queried with these methods.
 

### fc.Mass(bool wetMass)

* `wetMass`: wet mass if true, dry mass otherwise

**Returns**: Vessel mass in kg.


 Returns the mass of the vessel
 

***
## Math Category


 Provides MAS-native methods for common math primitives.  These methods generally
 duplicate the functions in the Lua math table, but by placing them in MAS, MAS
 can use native delegates instead of having to call into Lua (which is slower).
 

### fc.Abs(double value)

**Returns**: The absolute value of `value`.


 Returns the absolute value of `value`.
 

### fc.Ceiling(double value)

* `value`: The value to round


 Rounds a number up to the next integer.
 

### fc.Clamp(double value, double a, double b)

* `value`: The value to clamp.
* `a`: The first bound.
* `b`: The second bound.

**Returns**: The clamped value.


 Clamps `value` to stay within the range `a` to `b`, inclusive.  `a` does not
 have to be less than `b`.
 

### fc.Floor(double value)

* `value`: The value to round


 Rounds a number down to the next integer.
 

### fc.Max(double a, double b)

* `a`: The first value to test.
* `b`: The second value to test.

**Returns**: `a` if `a` is larger than `b`; `b` otherwise.


 Return the larger value
 

### fc.Min(double a, double b)

* `a`: The first value to test.
* `b`: The second value to test.

**Returns**: `a` if `a` is smaller than `b`; `b` otherwise.


 Return the smaller value
 

### fc.PseudoLog10(double sourceValue)

* `sourceValue`: An input number

**Returns**: A Log10-like representation of the input value.


 Apply a log10-like curve to the value.

 The exact formula is:

 ```
 if (abs(sourceValue) < 1.0)
   return sourceValue;
 else
   return (1 + Log10(abs(sourceValue))) * Sign(sourceValue);
 end
 ```
 

***
## Meta Category


 Meta variables and functions are variables provide information about the
 game, as opposed to the vessel.  They also include the `fc.Conditioned()`
 functions, which can provide some realism by disrupting lighting under
 low power or high G situations.
 

### fc.AssemblyLoaded(string assemblyName)

**Returns**: 1 if the named assembly is loaded, 0 otherwise.


 Checks for the existence of the named assembly (eg, `fc.AssemblyLoaded("MechJeb2")`).
 This can be used to determine
 if a particular mod has been installed when that mod is not directly supported by
 Avionics Systems.
 

### fc.Conditioned(object value)

* `value`: A numeric value or a boolean

**Returns**: `value` if the conditions above are not met.


 Applies some "realism" conditions to the variable to cause it to
 return zero under two general conditions:

 1) When there is no power available (the config-file-specified
 power variable is below 0.0001), or

 2) The craft is under high g-loading.  G-loading limits are defined
 in the per-pod config file.  When these limits are exceeded, there
 is a chance (also defined in the config file) of the variable being
 interrupted.  This chance increases as the g-forces exceed the
 threshold using a square-root curve.

 The variable `fc.Conditioned(1)` behaves the same as the RasterPropMonitor
 ASET Props custom variable `CUSTOM_ALCOR_POWEROFF`, with an inverted
 value (`CUSTOM_ALCOR_POWEROFF` returns 1 to indicate "disrupt", but
 `fc.Conditioned(1)` returns 0 instead).

 For boolean parameters, `true` is treated as 1, and `false` is treated
 as 0.
 

### fc.HoursPerDay()

**Returns**: 6 for Kerbin time, 24 for Earth time


 Returns the number of hours per day, depending on whether the game
 is configured for the Earth calendar or the Kerbin calendar.
 

### fc.KerbinTime()


 Returns 1 if KSP is configured for the Kerbin calendar (6 hour days);
 returns 0 for Earth days (24 hour).
 

### fc.LogMessage(string message)

* `message`: The string to write.  Strings may be formatted using the Lua string library, or using the `..` concatenation operator.


 Log messages to the KSP.log.  Messages will be prefixed with
 [MASFlightComputerProxy].
 

### fc.MASVersion()

**Returns**: MAS Version in string format.


 Returns the version number of the MAS plugin, as a string,
 such as `1.0.1.12331`.
 

### fc.PlayAudio(string sound, double volume)

* `sound`: The name of the sound to play.
* `volume`: The volume to use for playback, with 1.0 equal to default volume.

**Returns**: Returns 1 if the audio was played, 0 if it was not found or otherwise not played.


 Play the audio file specified in `sound`, at the volume specified in `volume`.

 **NOT IMPLEMENTED YET.**
 

### fc.RecoverVessel()

**Returns**: 1 if the craft can be recovered (although it is also recovered immediately), 0 otherwise.


 Recover the vessel if it is recoverable.  Has no effect if the craft can not be
 recovered.
 

### fc.ScrollingMarquee(string inputString, double maxChars, double scrollRate)

* `inputString`: The string to use for the marquee.
* `maxChars`: The maximum number of characters in the string to display.
* `scrollRate`: The frequency, in seconds, that the marquee advances.

**Returns**: A substring of no more than `maxChars` length.


 The ScrollingMarquee function takes a string, `input`, and it returns a substring
 of maximum length `maxChars`.  The substring that is returned changes every
 `scrollRate` seconds if the string length is greater than `maxChars`, allowing
 for a scrolling marquee effect.  Using this method with the Repetition Scrolling
 font can simulate an LED / LCD display.

 Note that characters advance one character width at a time - it is not a smooth
 sliding movement.
 

### fc.VesselRecoverable()

**Returns**: 1 if the craft can be recovered, 0 otherwise.


 Returns 1 if the vessel is recoverable, 0 otherwise.
 

***
## Orbit Parameters Category


 Information on the vessel's current orbit are available in this category.
 

### fc.Apoapsis()


 Returns the orbit's apoapsis (from datum) in meters.
 

### fc.Eccentricity()


 Return the eccentricity of the orbit.
 

### fc.Inclination()

**Returns**: Inclination in degrees.


 Return the vessel's orbital inclination.
 

### fc.NextSoI()

**Returns**: 0 if the orbit does not transition.  1 if the vessel will encounter a body, -1 if the vessel will escape the current body.


 Returns 1 if the next SoI change is an 'encounter', -1 if it is an
 'escape', and 0 if the orbit is not changing SoI.
 

### fc.OrbitPeriod()

**Returns**: Orbital period, seconds.  Zero if the craft is not in flight.


 Returns the orbital period, in seconds.
 

### fc.Periapsis()


 Returns the orbits periapsis (from datum) in meters.
 

### fc.SemiMajorAxis()

**Returns**: SMA in meters.


 Returns the semi-major axis of the current orbit.  When the SMA
 matches a body's synchronous orbit SMA, the vessel is in a synchronous orbit.
 

***
## Orientation Category


 Variables related to the vessel's orientation in space, relative to a target,
 or relative to the surface, are here.
 

### fc.AngleOfAttack()

**Returns**: The angle of attack, in degrees


 Returns the angle of attack of the vessel.  If FAR is installed,
 FAR's results are used.
 

### fc.Heading()


 Return heading relative to the surface in degrees [0, 360)
 

### fc.Pitch()


 Return pitch relative to the surface [-90, 90]
 

### fc.PitchAntiNormal()


 Pitch of the vessel relative to the orbit anti-normal vector.
 

### fc.PitchAntiTarget()


 Pitch of the vessel relative to the vector pointing away from the target.
 

### fc.PitchDockingAlignment()


 Returns the pitch component of the angle between a target docking
 port and a reference (on Vessel) docking port; 0 if the target is
 not a docking port or if the reference transform is not a docking
 port.
 

### fc.PitchManeuver()


 Pitch of the vessel relative to the next scheduled maneuver vector.
 

### fc.PitchNormal()


 Pitch of the vessel relative to the orbit normal vector.
 

### fc.PitchRate()


 Returns the pitch rate of the vessel in degrees/sec
 

### fc.PitchPrograde()


 Pitch of the vessel relative to the orbital prograde vector.
 

### fc.PitchRadialIn()


 Pitch of the vessel relative to the orbital Radial In vector.
 

### fc.PitchRadialOut()


 Pitch of the vessel relative to the orbital Radial Out vector.
 

### fc.PitchRetrograde()


 Pitch of the vessel relative to the orbital retrograde vector.
 

### fc.PitchSurfacePrograde()


 Pitch of the vessel relative to the surface prograde vector.
 

### fc.PitchSurfaceRetrograde()


 Pitch of the vessel relative to the surface retrograde vector.
 

### fc.PitchTarget()


 Pitch of the vessel relative to the vector pointing at the target.
 

### fc.PitchTargetPrograde()


 Pitch of the vessel relative to the target relative prograde vector.
 

### fc.PitchTargetRetrograde()


 Pitch of the vessel relative to the target relative retrograde vector.
 

### fc.ReferenceTransformType()


 Returns a number identifying what the current reference transform is:
 1: The current IVA pod (if in IVA)
 2: A command pod or probe control part.
 3: A docking port
 4: A Grapple Node (Claw)
 0: Unknown.
 

### fc.Roll()


 Return roll relative to the surface. [-180, 180]
 

### fc.RollDockingAlignment()


 Returns the roll angle between the vessel's reference transform and a targeted docking port.
 If the target is not a docking port, returns 0;
 

### fc.RollRate()


 Returns the roll rate of the vessel in degrees/sec
 

### fc.Sideslip()

**Returns**: Sideslip in degrees.


 Returns the vessel's current sideslip.  If FAR is installed,
 it will use FAR's computation of sideslip.
 

### fc.YawAntiNormal()


 Yaw of the vessel relative to the orbit's anti-normal vector.
 

### fc.YawAntiTarget()


 Yaw of the vessel relative to the vector pointing away from the target.
 

### fc.YawDockingAlignment()


 Returns the yaw angle between the vessel's reference transform and a targeted docking port.
 If the target is not a docking port, returns 0;
 

### fc.YawManeuver()


 Yaw of the vessel relative to the next scheduled maneuver vector.
 

### fc.YawNormal()


 Yaw of the vessel relative to the orbit's normal vector.
 

### fc.YawRate()


 Returns the yaw rate of the vessel in degrees/sec
 

### fc.YawPrograde()


 Yaw of the vessel relative to the orbital prograde vector.
 

### fc.YawRadialIn()


 Yaw of the vessel relative to the radial in vector.
 

### fc.YawRadialOut()


 Yaw of the vessel relative to the radial out vector.
 

### fc.YawRetrograde()


 Yaw of the vessel relative to the orbital retrograde vector.
 

### fc.YawSurfacePrograde()


 Yaw of the vessel relative to the surface prograde vector.
 

### fc.YawSurfaceRetrograde()


 Yaw of the vessel relative to the surface retrograde vector.
 

### fc.YawTarget()


 Yaw of the vessel relative to the vector pointing at the target.
 

### fc.YawTargetPrograde()


 Yaw of the vessel relative to the target relative prograde vector.
 

### fc.YawTargetRetrograde()


 Yaw of the vessel relative to the target relative retrograde vector.
 

***
## Periodic Variables Category


 Periodic variables change value over time, based on a requested
 frequency.
 

### fc.PeriodSine(double period)

* `period`: The period of the change, in cycles/second (Hertz).

**Returns**: A number between -1 and +1.


 Returns a periodic variable that follows a sine-wave curve.
 

### fc.PeriodStep(double period)

* `period`: The period of the change, in cycles/second (Hertz).

**Returns**: 0 or 1


 Returns a stair-step periodic variable (changes from 0 to 1 to 0 with
 no ramps between values).
 

***
## Persistent Vars Category


 Persistent variables are the primary means of data storage in Avionics Systems.
 As such, there are many ways to set, alter, or query these variables.

 Persistent variables may be numbers or strings.  Several of the setter and
 getter functions in this category will convert the variable automatically
 from one to the other (whenever possible), but it is the responsibility
 of the prop config maker to make sure that text and numbers are not
 intermingled when a specific persistent variable will be used as a number.
 

### fc.AddPersistent(string persistentName, double amount)

* `persistentName`: The name of the persistent variable to change.
* `amount`: The amount to add to the persistent variable.

**Returns**: The new value of the persistent variable, or the name of the variable if it could not be converted to a number.


 This method adds an amount to the named persistent.  If the variable
 did not already exist, it is created and initialized to 0 before
 adding `amount`.  If the variable was a string, it is converted to
 a number before adding `amount`.

 If the variable cannot converted to a number, the variable's name is
 returned, instead.
 

### fc.AddPersistentClamped(string persistentName, double amount, double minValue, double maxValue)

* `persistentName`: The name of the persistent variable to change.
* `amount`: The amount to add to the persistent variable.
* `minValue`: The minimum value of the variable.  If adding `amount` to the variable
 causes it to be less than this value, the variable is set to this value, instead.
* `maxValue`: The maximum value of the variable.  If adding `amount` to the variable
 causes it to be greater than this value, the variable is set to this value, instead.

**Returns**: The new value of the persistent variable, or the name of the variable if it could not be
 converted to a number.


 This method adds an amount to the named persistent.  The result
 is clamped to the range [minValue, maxValue].

 If the variable
 did not already exist, it is created and initialized to 0 before
 adding `amount`.  If the variable was a string, it is converted to
 a number before adding `amount`.

 If the variable cannot converted to a number, the variable's name is
 returned, instead.
 

### fc.AddPersistentWrapped(string persistentName, double amount, double minValue, double maxValue)

* `persistentName`: The name of the persistent variable to change.
* `amount`: The amount to add to the persistent variable.
* `minValue`: The minimum value of the variable.  If adding `amount` would make the
 variable less than `minValue`, MAS sets the variable to `maxValue` minus the
 difference.
* `maxValue`: The maximum value of the variable.  If adding `amount` would make the
 variable greather than `maxValue`, MAS sets the variable to `minValue` plus the overage.

**Returns**: The new value of the persistent variable, or the name of the variable if it could not be
 converted to a number.


 This method adds an amount to the named persistent.  The result
 wraps around the range [minValue, maxValue].  This feature is used,
 for instance, for
 adjusting a heading between 0 and 360 degrees without having to go
 from 359 all the way back to 0.  `maxValue` is treated as an alias
 for `minValue`, so if adding to a persistent value makes it equal
 exactly `maxValue`, it is set to `minValue` instead.  With the heading
 example above, for instance, you would use `fc.AddPersistentWrapped("SomeVariableName", 1, 0, 360)`.

 To make a counter that runs from 0 to 2 before wrapping back to 0
 again, `fc.AddPersistentWrapped("SomeVariableName", 1, 0, 3)`.

 If the variable
 did not already exist, it is created and initialized to 0 before
 adding `amount`.  If the variable was a string, it is converted to
 a number before adding `amount`.

 If the variable cannot converted to a number, the variable's name is
 returned, instead.

 If minValue and maxValue are the same, `amount` is treated as zero (nothing is added).
 

### fc.AppendPersistent(string persistentName, string addon, double maxLength)

* `persistentName`: The name of the persistent variable to change.
* `amount`: The amount to add to the persistent variable.
* `maxLength`: The maximum number of characters allowed in the
 string.  Characters in excess of this amount are not added to the persistent.

**Returns**: The new string.


 Append the string `addon` to the persistent variable `persistentName`, but
 only up to the specified maximum length.  If the persistent does not exist,
 it is created and initialized to `addon`.  If the persistent is a numeric value,
 it is converted to a string, and then `addon` is added.
 

### fc.SetPersistent(string persistentName, object value)

* `persistentName`: The name of the persistent variable to change.
* `value`: The new number or text string to use for this persistent.

**Returns**: `value`


 Set a persistent to `value`.  `value` may be either a string or
 a number.  The existing value of the persistent is replaced.
 

### fc.TogglePersistent(string persistentName)

* `persistentName`: The name of the persistent variable to change.

**Returns**: 0 or 1.  If the variable was a string, and it could not be converted
 to a number, `persistentName` is returned, instead.


 Toggle a persistent between 0 and 1.

 If the persistent is a number, it becomes 0 if it was a
 positive number and it becomes 1 if it was previously %lt;= 0.

 If the persistent was a string, it is converted to a number, and
 the same rule is applied.
 

***
## Position Category


 The Position category provides information about the vessel's position
 relative to a body (latitude and longitude) as well as landing predictions
 and the like.
 

### fc.LandingAltitude()


 Returns the predicted altitude of landing.  Uses
 MechJeb if its landing computer is active.
 

### fc.LandingLatitude()


 Returns the predicted latitude of landing.  Uses
 MechJeb if its landing computer is active.
 

### fc.LandingLongitude()


 Returns the predicted longitude of landing.  Uses
 MechJeb if its landing computer is active.
 

### fc.LandingPredictorActive()


 Returns 1 if landing predictions are valid.  Automatically selects
 MechJeb if its landing computer is active.
 

### fc.Latitude()


 Return the vessel's latitude.
 

### fc.Longitude()


 Return the vessel's longitude.
 

***
## Power Production Category


 Queries and controls related to power production belong in this category.

 For all of these components, if the player has changed the `ElectricCharge` field
 in the MAS config file, these components will track that resource instead.
 

### fc.AlternatorCount()

**Returns**: Number of alternator modules.


 Returns the number of alternators on the vessel.
 

### fc.AlternatorOutput()

**Returns**: Units of ElectricCharge/second


 Returns the current net output of the alternators.
 

### fc.FuelCellCount()

**Returns**: Number of fuel cells.


 Returns the number of fuel cells on the vessel.  Fuel cells are defined
 as ModuleResourceConverter units that output `ElectricCharge` (or whatever
 the player-selected override is in the MAS config file).
 

### fc.FuelCellOutput()

**Returns**: Units of ElectricCharge/second.


 Returns the current output of installed fuel cells.
 

### fc.GeneratorCount()

**Returns**: Number of generator.s


 Returns the number of generators on the vessel.  Generators
 are and ModuleGenerator that outputs `ElectricCharge`.
 

### fc.GeneratorOutput()

**Returns**: Output in ElectricCharge/sec.


 Returns the current output of installed generators.
 

### fc.GetFuelCellActive()

**Returns**: 1 if any fuel cell is switched on; 0 otherwise.


 Returns 1 if at least one fuel cell is enabled; 0 otherwise.
 

### fc.SolarPanelCount()

**Returns**: The number of solar panel modules on the vessel.


 Returns the number of solar panels on the vessel.
 

### fc.SolarPanelDamaged()

**Returns**: 1 is all solar panels are damaged; 0 otherwise.


 Returns 1 if all solar panels are damaged.
 

### fc.SolarPanelDeployable()

**Returns**: 1 if any solar panel is retracted and available to deploy; 0 otherwise.


 Returns 1 if at least one solar panel may be deployed.
 

### fc.SolarPanelMoving()

**Returns**: 1 if any solar panels are moving (deploying or retracting).


 Returns 1 if at least one solar panel is moving.
 

### fc.SolarPanelOutput()

**Returns**: Solar panel output in ElectricCharge/sec.


 Returns the current output of installed solar panels.
 

### fc.SolarPanelPosition()

**Returns**: Panel Position (a number between 0 and 4); 1 if no panels are installed.


 Returns a number representing deployable solar panel position:

 * 0 = Broken
 * 1 = Retracted
 * 2 = Retracting
 * 3 = Extending
 * 4 = Extended

 If there are multiple panels, the first non-broken panel's state
 is reported; if all panels are broken, the state will be 0.
 

### fc.SolarPanelRetractable()

**Returns**: 1 if a solar panel is deployed, and it may be retracted; 0 otherwise.


 Returns 1 if at least one solar panel is retractable.
 

### fc.ToggleFuelCellActive()

**Returns**: 1 if fuel cells are now active, 0 if they're off or they could not be toggled.


 Toggles fuel cells from off to on or vice versa.  Fuel cells that can
 not be manually controlled are not toggled.
 

### fc.ToggleSolarPanel()

**Returns**: 1 if at least one panel is moving; 0 otherwise.


 Deploys / undeploys solar panels.
 

***
## Radar Category


 The Radar category provides the interface for controlling MASRadar
 modules installed on the craft.
 

### fc.RadarActive()

**Returns**: 1 if any radar is switched on; 0 otherwise.


 Returns 1 if any radars are turned on; 0 otherwise.
 

### fc.RadarCount()

**Returns**: The count of the number of radar units installed on the vessel, 0 or higher.


 Returns the number of radar modules available on the vessel.
 

### fc.ToggleRadar()


 Toggle any installed radar from active to inactive.
 

***
## Random Category


 Random number generators are in this category.
 

### fc.Random()

**Returns**: A uniformly-distributed pseudo-random number in the range [0, 1].


 Return a random number in the range of [0, 1]
 

### fc.RandomNormal(double mean, double stdDev)

* `mean`: The desired mean of the normal distribution.
* `stdDev`: The desired standard deviation of the normal distribution.

**Returns**: A pseudo-random number that emulates a normal distribution.  See the summary for more detail.


 Return an approximation of a normal distribution with a mean and
 standard deviation as specified.  The actual result falls in the
 range of (-7, +7) for a mean of 0 and a standard deviation of 1.

 fc.RandomNormal uses a Box-Muller approximation method modified
 to prevent a 0 in the u component (to avoid trying to take the
 log of 0).  The number was tweaked so for all practical purposes
 the range of numbers is about (-7, +7), as explained above.
 

***
## RCS Category


 The RCS controls may be accessed in this category along with status
 variables.
 

### fc.AnyRCSDisabled()

**Returns**: 1 if any ports are disabled; 0 if all are enabled or there are no RCS ports.


 Returns 1 if any RCS ports are disabled on the vessel.
 

### fc.CurrentRCSThrust()

**Returns**: A value between 0.0 and 1.0.


 Returns the current thrust percentage of all enabled RCS thrusters.  This number counts only active
 RCS ports.  Even so, it is possible for the result to be less than 1.0. For instance, if some thrusters
 are firing at less than full power to maintain orientation while translating, the net thrust will be
 less than 1.0.

 The result does not account for thrust reductions in the atmosphere due to lower ISP, so sea level thrust
 will be a fraction of full thrust.
 

### fc.EnableAllRCS()


 Enables any RCS ports that have been disabled.
 

### fc.RCSHasActions()

**Returns**: 1 if any actions are assigned to the RCS group.


 Returns 1 if the RCS action group has any actions attached to it.  Note that
 RCS thrusters don't neccessarily appear here.
 

### fc.GetRCS()

**Returns**: 1 if the RCS group is enabled, 0 otherwise.


 Returns 1 if RCS is on, 0 otherwise.
 

### fc.GetRCSActive()


 Returns 1 if any RCS thrusters are firing, 0 otherwise.
 

### fc.GetRCSThrustLimit()

**Returns**: A weighted average between 0 (no thrust) and 1 (full rated thrust).


 Returns the thrust-weighted average of the RCS thrust limit for
 all enabled RCS thrusters.
 

### fc.HasRCS()


 Returns 1 if there is at least once RCS module on the vessel.
 

### fc.SetRCS(bool active)

* `active`: `true` to enable RCS, `false` to disable RCS.


 Set the state of RCS.
 

### fc.SetRCSThrustLimit(double limit)

* `limit`: A value between 0 (no thrust) and 1 (full thrust).


 Set the maximum thrust limit of the RCS thrusters.
 

### fc.ToggleRCS()


 Toggle RCS off-to-on or vice versa.
 

***
## Reaction Wheels Category


 Methods for controlling and reporting information from reaction wheels are in this
 category.

 Unlike other categories, the reaction wheels methods can be used to inspect the
 reaction wheels installed in the current pod (when `currentPod` is true), or the
 methods can be used to inspect all reaction wheels *not* in the current pod (when
 `currentPod` is false).  To inspect values for all reaction wheels (current pod
 and rest of vessel), sum the results together (with the exception of ReactionWheelState).
 

### fc.ReactionWheelPitch(bool currentPod, bool absoluteTorque)

* `currentPod`: If `true`, the state of the current pod's reaction wheel is reported.
 If `false`, the state of all other reaction wheels are reported.
* `absoluteTorque`: If `true`, returns the pitch torque in kN.  If `false`, returns the
 torque as a percentage of maximum.

**Returns**: Pitch torque.  Negative values indicate pitch down.  See summary for details.


 Returns the current amount of torque being applied for pitch.

 When `absoluteTorque` is true, the value that is returns is a signed
 value that ranges from the -PitchTorque to + PitchTorque.

 When `absoluteTorque` is false, the value is a percentage of maximum,
 ranging from -1 to +1, where -1 indicates maximum torque in the negative
 direction.
 

### fc.ReactionWheelRoll(bool currentPod, bool absoluteTorque)

* `currentPod`: If `true`, the state of the current pod's reaction wheel is reported.
 If `false`, the state of all other reaction wheels are reported.
* `absoluteTorque`: If `true`, returns the roll torque in kN.  If `false`, returns the
 torque as a percentage of maximum.

**Returns**: Roll torque.  Negative values indicate roll anti-clockwise.  See summary for details.


 Returns the current amount of torque being applied for roll.

 When `absoluteTorque` is true, the value that is returns is a signed
 value that ranges from the -PitchTorque to + PitchTorque.

 When `absoluteTorque` is false, the value is a percentage of maximum,
 ranging from -1 to +1, where -1 indicates maximum torque in the negative
 direction.
 

### fc.ReactionWheelState(bool currentPod)

* `currentPod`: If `true`, the state of the current pod's reaction wheel is reported.
 If `false`, the state of all other reaction wheels are reported.

**Returns**: -1, 0, or 1 as described in the summary.


 Returns the state of any reaction wheels installed in the current IVA pod.
 Possible values are:

 * **-1**: Reaction wheel damaged, disabled, or not installed.
 * **0**: Reaction wheel enabled and idle.
 * **+1**: Reaction wheel enabled and applying torque.

 When `currentPod` is `false`, the value indicates whether *any* wheel is
 applying torque.  If none are active, the value indicates whether *any*
 wheel is idle.
 

### fc.ToggleReactionWheel(bool currentPod)

* `currentPod`: If `true`, the current pod's reaction wheel is toggled.
 If `false`, all other reaction wheels are toggled.


 Toggle the reaction wheels, either on the current pod or all wheels
 outside of the current pod.
 

### fc.ReactionWheelYaw(bool currentPod, bool absoluteTorque)

* `currentPod`: If `true`, the state of the current pod's reaction wheel is reported.
 If `false`, the state of all other reaction wheels are reported.
* `absoluteTorque`: If `true`, returns the yaw torque in kN.  If `false`, returns the
 torque as a percentage of maximum.

**Returns**: Yaw torque.  Negative values indicate yaw left.  See summary for details.


 Returns the current amount of torque being applied for yaw.

 When `absoluteTorque` is true, the value that is returns is a signed
 value that ranges from the -YawTorque to +YawTorque.

 When `absoluteTorque` is false, the value is a percentage of maximum,
 ranging from -1 to +1, where -1 indicates maximum torque in the negative
 direction.
 

***
## Resources Category


 The resource methods report the availability of various resources aboard the
 vessel.  They are grouped into three types.

 'Power' methods `PowerCurrent()`, etc,
 report the state of the resource identified in the MAS config file.  By default,
 this is `ElectricCharge`, but mods may use a different resource for power, instead.
 By using the 'Power' methods, IVA makers do not have to worry about adapting their
 IVA configurations for use with modded configurations, as long as the player has
 correctly configured MAS to use the alternative power name.

 'Propellant' methods track all of the active fuel types being used by ModuleEngines
 and ModuleEnginesFX.  Instead of reporting the current and maximum amounts in units,
 like the 'Resource' methods do, these methods report amounts in kilograms.  Using
 the propellant mass allows these methods to track alternate fuel types (such as mods
 using LHyd + Oxidizer), with the downside being mixed engine configurations, such as
 solid rockets + liquid-fueled engines) may be less helpful

 'Rcs' methods work similarly to the 'Propellant' methods, but they track resource types
 consumed by ModuleRCS and ModuleRCSFX.

 'Resource' methods that take a numeric parameter are ordinal resource listers.  The
 numeric parameter is a number from 0 to fc.ResourceCount() - 1.  This allows the
 IVA maker to display an alphabetized list of resources (on an MFD, for instance).

 'Resource' methods that take a string parameter return the named resource.  The name
 must match the `name` field of a `RESOURCE_DEFINITION` config node, or 0 will be returned.
 

### fc.PowerCurrent()

**Returns**: Current units of power.


 Returns the current level of available power for the designated
 "Power" resource; by default, this is ElectricCharge.
 

### fc.PowerDelta()


 Returns the rate of change in available power (units/sec) for the
 designated "Power" resource; by default, this is ElectricCharge.
 

### fc.PowerMax()


 Returns the maximum capacity of the resource defined as "power" in
 the config.  By default, this is ElectricCharge.
 

### fc.PowerPercent()


 Returns the current percentage of maximum capacity of the resource
 designated as "power" - in a stock installation, this would be
 ElectricCharge.
 

### fc.PowerThreshold(double firstBound, double secondBound)

* `firstBound`: The first boundary percentage, between 0 and 1.
* `secondBound`: The second boundary percentage, between 0 and 1.

**Returns**: 1 if the power percentage is between the listed bounds.


 Reports whether the vessel's power percentage falls between the two listed bounds.
 The bounds do not need to be in numerical order.

 If there is no power onboard, returns 0.  Doing so makes this
 function useful for alerts, for example.
 

### fc.PropellantCurrent()

**Returns**: The current mass of the active propellants in the vessel, in kg.


 Reports the total mass, in kg, of resources consumed by all currently-active engines on the vessel.
 

### fc.PropellantDelta()

**Returns**: The current propellant consumption rate, in kg/s.


 Reports the propellant consumption rate in kg/s for all active engines on the vessel.
 

### fc.PropellantMax()

**Returns**: The maximum propellant capacity, in kg.


 Reports the maximum amount of propellant, in kg, that may be carried aboard the vessel.
 

### fc.PropellantPercent()

**Returns**: The percentage of maximum propellant capacity that contains propellant, between 0 and 1.


 Reports the current percentage of propellant aboard the vessel.
 

### fc.PropellantStageCurrent()

**Returns**: The current mass of propellant accessible by the current stage, in kg.


 Reports the current amount of propellant available, in kg, to active engines on the current stage.
 

### fc.PropellantStageMax()

**Returns**: The maximum mass of propellant accessibly by the current stage, in kg.


 Reports the maximum amount of propellant available, in kg, to the active engiens on the
 current stage.
 

### fc.PropellantStagePercent()

**Returns**: The percentage of maximum stage propellant capacity that contains propellant, between 0 and 1.


 Reports the percentage of propellant remaining on the current stage for the active engines.
 

### fc.PropellantStageThreshold(double firstBound, double secondBound)

* `firstBound`: The first boundary percentage, between 0 and 1.
* `secondBound`: The second boundary percentage, between 0 and 1.

**Returns**: 1 if current stage propellant is between the listed bounds.


 Reports whether the current stage propellant percentage falls between the two listed bounds.
 The bounds do not need to be in numerical order.

 If there is no propellant on the current stage, returns 0.  Doing so makes this
 function useful for alerts, for example.
 

### fc.PropellantThreshold(double firstBound, double secondBound)

* `firstBound`: The first boundary percentage, between 0 and 1.
* `secondBound`: The second boundary percentage, between 0 and 1.

**Returns**: 1 if propellant is between the listed bounds.


 Reports whether the vessel's propellant percentage falls between the two listed bounds.
 The bounds do not need to be in numerical order.

 If there is no propellant or active engines, returns 0.  Doing so makes this
 function useful for alerts, for example.
 

### fc.RcsCurrent()

**Returns**: Total RCS propellant mass in kg.


 Tracks the current total mass of all resources consumed by installed RCS thrusters.
 

### fc.RcsDelta()

**Returns**: RCS propellant consumption rate in kg/s.


 Tracks the current resource consumption rate by installed RCS thrusters.
 

### fc.RcsMax()

**Returns**: Maximum propellant capacity in kg.


 Tracks the total mass that can be carried in all RCS propellant tanks.
 

### fc.RcsPercent()

**Returns**: Current RCS propellant supply, between 0 and 1.


 Tracks the percentage of total RCS propellant mass currently onboard.
 

### fc.RcsStageCurrent()

**Returns**: Available RCS propellant, in kg.


 Reports the current amount of RCS propellant available to the active stage.
 

### fc.RcsStageMax()

**Returns**: Maximum stage RCS propellant mass, in kg.


 Reports the maximum amount of RCS propellant storage accessible by the current stage.
 

### fc.RcsStagePercent()

**Returns**: Current stage percentage, between 0 and 1.


 Reports the percentage of RCS propellant mass available to the current stage.
 

### fc.RcsStageThreshold(double firstBound, double secondBound)

* `firstBound`: The first boundary percentage, between 0 and 1.
* `secondBound`: The second boundary percentage, between 0 and 1.

**Returns**: 1 if current stage RCS propellant is between the listed bounds.


 Reports whether the current stage RCS propellant percentage falls between the two listed bounds.
 The bounds do not need to be in numerical order.

 If there is no RCS propellant on the current stage, returns 0.  Doing so makes this
 function useful for alerts, for example.
 

### fc.RcsThreshold(double firstBound, double secondBound)

* `firstBound`: The first boundary percentage, between 0 and 1.
* `secondBound`: The second boundary percentage, between 0 and 1.

**Returns**: 1 if RCS propellant is between the listed bounds.


 Reports whether the vessel's RCS propellant percentage falls between the two listed bounds.
 The bounds do not need to be in numerical order.

 If there is no RCS propellant, returns 0.  Doing so makes this
 function useful for alerts, for example.
 

### fc.ResourceCount()


 Returns the total number of resources found on this vessel.
 

### fc.ResourceCurrent(double resourceId)


 Returns the current amount of the Nth resource from a name-sorted
 list of resources.
 

### fc.ResourceCurrent(string resourceName)


 Return the current amount of the named resource, or zero if the
 resource does not exist.
 

### fc.ResourceDelta(double resourceId)


 Returns the instantaneous change-per-second of the Nth resource,
 or zero if the Nth resource is invalid.

 A positive number means the resource is being consumed (burning fuel,
 for instance).
 

### fc.ResourceDelta(string resourceName)


 Returns the instantaneous change-per-second of the resource, or
 zero if the resource wasn't found.

 A positive number means the resource is being consumed (burning fuel,
 for instance).
 

### fc.ResourceDensity(double resourceId)

**Returns**: Density in kg / unit


 Returns the density of the Nth resource, or zero if it is invalid.
 

### fc.ResourceDensity(string resourceName)

**Returns**: Density in kg / unit


 Returns the density of the named resource, or zero if it wasn't found.
 

### fc.ResourceExists(double resourceId)


 Returns 1 if resourceId is valid (there is a resource with that
 index on the craft).
 

### fc.ResourceExists(string resourceName)


 Returns 1 if the named resource is valid (the vessel has storage for
 that resource).
 

### fc.ResourceMass(double resourceId)


 Returns the current mass of the Nth resource in kg.
 

### fc.ResourceMass(string resourceName)


 Returns the mass of the current resource supply
 in kg.
 

### fc.ResourceMassMax(double resourceId)


 Returns the maximum mass of the Nth resource.
 

### fc.ResourceMassMax(string resourceName)


 Returns the maximum mass of the resource in (units).
 

### fc.ResourceMax(double resourceId)


 Returns the maximum quantity of the Nth resource.
 

### fc.ResourceMax(string resourceName)


 Return the maximum capacity of the resource, or zero if the resource
 doesn't exist.
 

### fc.ResourceName(double resourceId)


 Returns the name of the Nth resource, or an empty string if it doesn't
 exist.
 

### fc.ResourcePercent(double resourceId)


 Returns the amount of the Nth resource remaining as a percentage in
 the range [0, 1].
 

### fc.ResourcePercent(string resourceName)


 Returns the amount of the resource remaining as a percentage in the
 range [0, 1].
 

### fc.ResourceStageCurrent(double resourceId)


 Returns the current amount of the Nth resource in the current stage.
 

### fc.ResourceStageCurrent(string resourceName)


 Returns the amount of the resource remaining in the current stage.
 

### fc.ResourceStageMax(double resourceId)


 Returns the max amount of the Nth resource in the current stage.
 

### fc.ResourceStageMax(string resourceName)


 Returns the maximum amount of the resource in the current stage.
 

### fc.ResourceStagePercent(double resourceId)


 Returns the max amount of the Nth resource in the current stage.
 

### fc.ResourceStagePercent(string resourceName)


 Returns the maximum amount of the resource in the current stage.
 

### fc.ResourceStageThreshold(string resourceName, double firstBound, double secondBound)

* `firstBound`: The first boundary percentage, between 0 and 1.
* `secondBound`: The second boundary percentage, between 0 and 1.

**Returns**: 1 if current stage resource percentage is between the listed bounds.


 Reports whether the named resource's current stage percentage falls between the two listed bounds.
 The bounds do not need to be in numerical order.

 If there is no such resource on the current stage, returns 0.  Doing so makes this
 function useful for alerts, for example.
 

### fc.ResourceThreshold(string resourceName, double firstBound, double secondBound)

* `firstBound`: The first boundary percentage, between 0 and 1.
* `secondBound`: The second boundary percentage, between 0 and 1.

**Returns**: 1 if the resource percentage is between the listed bounds.


 Reports whether the vessel's total resource percentage falls between the two listed bounds.
 The bounds do not need to be in numerical order.

 If there is no resource capacity onboard, returns 0.  Doing so makes this
 function useful for alerts, for example.
 

### fc.VesselPowered()

**Returns**: 1 if there is ElectricCharge, 0 otherwise.


 Returns 1 when there is at least 0.0001 units of power available
 to the craft.  By default, 'power' is the ElectricCharge resource,
 but users may change that in the MAS config file.
 

***
## SAS Category


 The SAS section provides methods to control and query the state of
 a vessel's SAS stability system.
 

### fc.GetPrecisionMode()

**Returns**: 1 if the controls are in precision mode, 0 if they are not.


 Returns whether the controls are configured for precision mode.
 

### fc.GetSAS()


 Returns 1 if SAS is on, 0 otherwise.
 

### fc.GetSASMode()

**Returns**: A number between 0 and 9, inclusive.


 Returns a number representing the SAS mode:

 * 0 = StabilityAssist
 * 1 = Prograde
 * 2 = Retrograde
 * 3 = Normal
 * 4 = Anti-Normal
 * 5 = Radial In
 * 6 = Radial Out
 * 7 = Target
 * 8 = Anti-Target
 * 9 = Maneuver Node
 

### fc.GetSASSpeedMode()


 Return the current speed display mode: 1 for orbit, 0 for surface,
 and -1 for target.
 

### fc.SASHasActions()


 Returns 1 if the SAS action group has actions assigned to it.
 

### fc.SetSAS(bool active)


 Set the SAS state to on or off per the parameter.
 

### fc.SetSASMode(double mode)

* `mode`: One of the modes listed above.  If an invalid value is provided, Stability Assist is set.

**Returns**: 1 if the mode was set, 0 if an invalid mode was specified


 Set the SAS mode.  Note that while you can set this mode when SAS is off, KSP
 sets it back to Stability Assist when SAS is switched on.  Valid modes are:

 * 0 = StabilityAssist
 * 1 = Prograde
 * 2 = Retrograde
 * 3 = Normal
 * 4 = Anti-Normal
 * 5 = Radial In
 * 6 = Radial Out
 * 7 = Target
 * 8 = Anti-Target
 * 9 = Maneuver Node
 

### fc.TogglePrecisionMode()

**Returns**: 1 if precision mode is now on, 0 if it is now off.


 Toggle precision control mode
 

### fc.ToggleSAS()

**Returns**: 1 if SAS is now on, 0 if it is now off.


 Toggles SAS on-to-off or vice-versa
 

### fc.ToggleSASSpeedMode()

**Returns**: The new speed mode (see `fc.GetSASSpeedMode()`).


 Toggles the SAS speed mode.
 

### fc.TrySetSASMode(VesselAutopilot.AutopilotMode mode)

* `mode`: Mode to set


 Internal method to set SAS mode and update the UI.
 TODO: Radial Out / Radial In may be backwards (either in the display,
 or in the enums).
 

***
## Speed, Velocity, and Acceleration Category


 Variables related to the vessels speed, velocity, and accelerations are grouped
 in this category.
 

### fc.Acceleration()

**Returns**: Acceleration in m/s^2.


 Returns the current acceleration of the vessel from engines, in m/s^2.
 

### fc.ApproachSpeed()

**Returns**: Approach speed in m/s.  Returns 0 if there is no target.


 Returns the approach speed (the rate of closure directly towards
 the target).  Returns 0 if there's no target or all relative
 movement is perpendicular to the approach direction.
 

### fc.CurrentSpeedModeSpeed()

**Returns**: Current speed in m/s.


 Returns the speed selected by the speed mode (surface, orbit, or target)
 in m/s.
 This value is equivalent to the speed displayed over the NavBall in the UI.
 

### fc.EquivalentAirspeed()

**Returns**: EAS in m/s.


 Compute equivalent airspeed based on current surface speed and atmospheric density.

 https://en.wikipedia.org/wiki/Equivalent_airspeed
 

### fc.GForce()

**Returns**: Current instantaneous force in Gs.


 Returns the magnitude g-forces currently affecting the craft, in gees.
 

### fc.HorizontalSpeed()

**Returns**: Horizontal surface speed in m/s.


 Measure of the surface speed of the vessel after removing the
 vertical component, in m/s.
 

### fc.IndicatedAirspeed()

**Returns**: IAS in m/s.


 Returns the indicated airspeed in m/s, based on current surface speed, atmospheric density, and Mach number.
 

### fc.MachNumber()

**Returns**: Vessel speed as a factor of the speed of sound.


 Returns the vessel's current Mach number (multiple of the speed of sound).
 This number only makes sense in an atmosphere.
 

### fc.OrbitSpeed()

**Returns**: Orbital speed in m/s.


 Return the orbital speed of the vessel in m/s
 

### fc.SpeedDisplayMode()

**Returns**: 1 for "Orbit" mode, 0 for "Surface" mode, and -1 for "Target" mode.


 Returns +1 if the KSP automatic speed display is set to "Orbit",
 +0 if it's "Surface", and -1 if it's "Target".  This mode affects
 SAS behaviors, so it's useful to know.
 

### fc.SurfaceForwardSpeed()

**Returns**: The vessel's velocity fore/aft velocity in m/s.


 Returns the component of surface velocity relative to the nose of
 the craft, in m/s.  If the vessel is near vertical, the 'forward'
 vector is treated as the vector that faces 'down' in a horizontal
 cockpit configuration.
 

### fc.SurfaceLateralSpeed()

**Returns**: The vessel's left/right velocity in m/s.  Right is positive; left is negative.


 Returns the lateral (right/left) component of surface velocity in
 m/s.  This value could become zero at extreme roll orientations.
 Positive values are to the right, negative to the left.
 

### fc.SurfaceSpeed()

**Returns**: Surface speed in m/s.


 Return the surface-relative speed of the vessel in m/s.
 

### fc.TargetSpeed()

**Returns**: Speed relative to the target in m/s.  0 if there is no target.


 Target-relative speed in m/s.  0 if no target.
 

### fc.AltitudeTerrainRate()

**Returns**: Rate of change of terrain altitude in m/s.


 Returns the rate at which the vessel's distance to the ground
 is changing.  This is the vertical speed as measured from vessel
 to surface, as opposed to measuring from a fixed altitude.  When
 over an ocean, sea level is used as the ground height (in other
 words, `fc.AltitudeTerrain(false)`).

 Because terrain may be rough, this value may be noisy.  It is
 smoothed using exponential smoothing, so the rate is not
 instantaneously precise.
 

### fc.VerticalSpeed()

**Returns**: Surface-relative vertical speed in m/s.


 Returns the vertical speed of the vessel in m/s.
 

***
## Staging Category


 Controls for staging a vessel, and controlling the stage lock, and information
 related to both staging and stage locks are all in the Staging category.
 

### fc.CurrentStage()

**Returns**: A whole number 0 or larger.


 Returns the current stage.
 

### fc.GetStageLocked()

**Returns**: 1 if staging is locked, 0 if staging is unlocked.


 Returns 1 if staging is locked, 0 otherwise.
 

### fc.SetStageLocked(bool locked)

* `locked`: `true` to lock staging, `false` to unlock staging.


 Sets stage locking to the specified setting (true or false).
 

### fc.Stage()

**Returns**: 1 if the vessel staged; 0 otherwise.


 Activate the next stage.
 

### fc.StageReady()

**Returns**: 1 if the vessel can stage, and staging is unlocked; 0 otherwise.


 Can the vessel stage?
 

### fc.ToggleStageLocked()

**Returns**: 1 if staging is now locked; 0 if staging is now unlocked.


 Toggle the stage lock on or off.  Returns the new state.
 

***
## Target and Rendezvous Category


 The Target and Rendezvous section providesd functions and methods related to
 targets and rendezvous operations with a target.  These methods include raw
 distance and velocities as well as target name and classifiers (is it a vessel,
 a celestial body, etc).
 

### fc.ClearTarget()

**Returns**: 1 if the target was cleared, 0 otherwise.


 Clears any targets being tracked.
 

### fc.TargetAltitude()

**Returns**: Target altitude in meters.


 Returns the altitude of the target, or 0 if there is no target.
 

### fc.TargetAngle()

**Returns**: Returns 0 if the target is directly in front of the vessel, or
 if there is no target; returns a number up to 180 in all other cases.  Value is in degrees.


 Returns the raw angle between the target and the nose of the vessel,
 or 0 if there is no target.
 

### fc.TargetApoapsis()

**Returns**: Target's Ap in meters, or 0 if there is no target.


 Returns the target's apoapsis.
 

### fc.TargetClosestApproachDistance()

**Returns**: Closest approach distance in meters, or 0 if there is no target.


 Returns the distance of the closest approach to the target during the
 next orbit.  If the target is a celestial body, the closest approach
 distance reports the predicted periapsis, with a value of 0 indicating
 lithobraking (impact).
 

### fc.TargetClosestApproachTime()

**Returns**: Time to closest approach in seconds, or 0 if there is no target.


 Returns the time until the closest approach to the target.
 

### fc.TargetDistance()

**Returns**: Target distance in meters, or 0 if there is no target.


 Returns the distance to the current target in meters, or 0 if there is no target.
 

### fc.TargetDistanceX()

**Returns**: Distance in meters.  Positive means the target is to the right,
 negative means to the left.


 Returns the displacement between the target vessel and the reference
 transform on the horizontal (reference-transform relative) plane in
 meters, with target to the right = +X and left = -X.
 

### fc.TargetDistanceY()

**Returns**: Distance in meters.  Positive means the target is above the
 craft, negative means below.


 Returns the displacement between the target vessel and the reference
 transform on the vertical (rt-relative) plane in meters, with target
 up = +Y and down = -Y.
 

### fc.TargetDistanceZ()

**Returns**: Distance in meters.  Positive indicates a target in front
 of the craft, negative indicates behind.


 Returns the displacement between the target vessel and the reference
 transform on the Z (fore/aft) axis in meters, with target ahead = +Z
 and behind = -Z
 

### fc.TargetEccentricity()

**Returns**: Returns the target orbit's eccentricity.


 Returns the eccentricity of the target's orbit, or 0 if there is no
 target.
 

### fc.TargetInclination()

**Returns**: Target orbital inclination in degrees, or 0 if there is no target.


 Returns the orbital inclination of the target, or 0 if there is no target.
 

### fc.TargetIsVessel()

**Returns**: 1 for vessel or docking port targets, 0 otherwise.


 Returns 1 if the target is a vessel (vessel or Docking Port); 0 otherwise.
 

### fc.TargetLatLonValid()

**Returns**: 1 for vessel, docking port, or waypoint targets, 0 otherwise.


 Returns whether the latitude / longitude of the target are
 currently valid.  Only vessels, docking ports, and position
 targets will have valid lat/lon.
 

### fc.TargetLatitude()

**Returns**: Latitude in degrees.  Positive values are north of the
 equator, and negative values are south.


 Returns the target latitude for targets that have valid latitudes
 (vessel, docking port, position targets).
 

### fc.TargetLongitude()

**Returns**: Longitude in degrees.  Negative values are west of the prime
 meridian, and positive values are east of it.


 Returns the target longitude for targets that have valid longitudes
 (vessel, docking port, position targets).
 

### fc.TargetName()

**Returns**: The name of the current target, or "" if there is no target.


 Get the name of the current target, or an empty string if there
 is no target.
 

### fc.TargetNextMoon()

**Returns**: Returns 1 if a moon was targeted.  0 otherwise.


 Sets the target to the next moon of the body that vessel currently orbits.  If there
 are no moons orbiting the current body, nothing happens.

 If the vessel is currently targeting anything other than a moon of the current body,
 that target is cleared and the first moon is selected, instead.

 Moon order is based on the order that the moons appear in the CelestialBody's list of
 worlds.

 If the vessel is currently orbiting the Sun, this method will target planets.
 

### fc.TargetPeriapsis()

**Returns**: Target's Pe in meters, or 0 if there is no target.


 Returns the target's periapsis.
 

### fc.TargetRelativeInclination()

**Returns**: Inclination in degrees.  Returns 0 if there is no target, or the
 target orbits a different celestial body.


 Returns the relative inclination between the vessel and the target.
 

### fc.TargetSameSoI()

**Returns**: 1 if the target is in the same SoI; 0 if not, or if there is no target.


 Returns 1 if there is a target, and it is in the same SoI as the
 vessel (for example: both orbiting Kerbin, or both orbiting the Mun, but not
 one orbiting Kerbin, and the other orbiting the Mun).
 

### fc.TargetSMA()

**Returns**: SMA in meters, or 0 if there is no target.


 Returns the semi-major axis of the target's orbit.
 

### fc.TargetTimeToAp()

**Returns**: Time to Ap in seconds, or 0 if there's no target.


 Returns the time until the target's next apoapsis.
 

### fc.TargetTimeToPe()

**Returns**: Time to Pe in seconds, or 0 if there's no target.


 Returns the time until the target's next periapsis.
 

### fc.TargetType()

**Returns**: A number between 0 and 5 (inclusive)


 Returns a number identifying the target type.  Valid results are:

 * 0: No target
 * 1: Target is a Vessel
 * 2: Target is a Docking Port
 * 3: Target is a Celestial Body
 * 4: Target is a Waypoint
 * 5: Target is an asteroid *(not yet implemented)*
 

### fc.TargetVelocityX()

**Returns**: Velocity in m/s.  Positive means the vessel is moving 'right' relative
 to the target, and negative means 'left'.


 **UNTESTED:** signs may be incorrect.  Please report results testing this
 method.

 Returns the target's velocity relative to the left-right axis of the vessel.
 

### fc.TargetVelocityY()

**Returns**: Velocity in m/s.  Positive means the vessel is moving 'up'
 relative to the target, negative means relative 'down'.


 **UNTESTED:** signs may be incorrect.  Please report results testing this
 method.

 Returns the target's velocity relative to the top-bottom axis of the
 vessel (the top / bottom of the vessel from the typical inline IVA's
 perspective).
 

### fc.TargetVelocityZ()

**Returns**: Velocity in m/s.  Positive means approaching, negative means departing.


 **UNTESTED:** signs may be incorrect.  Please report results testing this
 method.

 Returns the target's velocity relative to the forward-aft axis of
 the vessel (the nose of an aircraft, the 'top' of a vertically-launched
 craft).
 

### fc.TransferDeltaV()

**Returns**: ΔV in m/s to transfer to the target. 0 if there is no target.


 **UNIMPLEMENTED:** This function is a placeholder that does not return
 valid numbers at the present.

 Reports the delta-V required to transfer to the target's orbit.
 

***
## Thermal Category


 The Thermal section contains temperature monitoring values.
 

### fc.AmbientTemperature(bool useKelvin)

* `useKelvin`: If true, the temperature is returned in Kelvin; if false, the temperature is in Celsius.

**Returns**: Ambient temperature in Kelvin or Celsius.


 Returns the current atmosphere / ambient temperature outside the
 craft.
 

### fc.CabinTemperature(bool useKelvin)

* `useKelvin`: If true, the temperature is returned in Kelvin; if false, the temperature is in Celsius.

**Returns**: Cabin temperature in Kelvin or Celsius.


 Returns the temperature of the current IVA's cabin atmosphere, if the
 pod has the appropriate PartModule (MASClimateControl).  Otherwise,
 the part's internal temperature is provided.
 

### fc.ExternalTemperature(bool useKelvin)

* `useKelvin`: If true, the temperature is returned in Kelvin; if false, the temperature is in Celsius.

**Returns**: External temperature in Kelvin or Celsius.


 Returns the current temperature outside the vessel.
 

### fc.HottestEngineTemperature(bool useKelvin)

* `useKelvin`: If true, the temperature is returned in Kelvin; if false, the temperature is in Celsius.

**Returns**: Current temperature of the hottest engine in Kelvin or Celsius.


 Returns the current temperature of the hottest engine, where hottest engine
 is defined as "closest to its maximum temperature".
 

### fc.HottestEngineTemperatureMax(bool useKelvin)

* `useKelvin`: If true, the temperature is returned in Kelvin; if false, the temperature is in Celsius.

**Returns**: Current temperature of the hottest engine in Kelvin or Celsius.


 Returns the maximum temperature of the hottest engine, where hottest engine
 is defined as "closest to its maximum temperature".
 

### fc.InternalTemperature(bool useKelvin)

* `useKelvin`: If true, the temperature is returned in Kelvin; if false, the temperature is in Celsius.

**Returns**: Current temperature of the interior of the current IVA pod in Kelvin or Celsius.


 Returns the interior temperature of the current IVA pod.  This is the part's interior
 temperature.  For cabin temperature (with the appropriate mods), use
 `fc.CabinTemperature()`.
 

### fc.RadiatorActive()

**Returns**: 1 if any radiators are active, or 0 if no radiators are active or no radiators
 are installed.


 Returns 1 if there is at least one radiator active on the vessel.
 

### fc.RadiatorDamaged()


 Returns 1 if the deployable radiators are damaged.
 

### fc.RadiatorDeployable()

**Returns**: 1 if any radiators may be deployed, or 0 if no radiators may be deployed
 or no radiators are installed.


 Returns 1 if at least one radiator may be deployed.
 

### fc.RadiatorInactive()

**Returns**: 1 if any radiators are inactive, or 0 if no radiators are inactive or no radiators
 are installed.


 Returns 1 if there is at least one radiator inactive on the vessel.
 

### fc.RadiatorMoving()

**Returns**: 1 if a deployable radiator is moving, or 0 if none are moving.


 Returns 1 if at least one radiator on the vessel is deploying or
 retracting.
 

### fc.RadiatorPosition()

**Returns**: Radiator Position (a number between 0 and 4); 1 if no radiators are installed.


 Returns a number representing deployable radiator position:

 * 0 = Broken
 * 1 = Retracted
 * 2 = Retracting
 * 3 = Extending
 * 4 = Extended

 If there are multiple radiators, the first non-broken radiator's state
 is reported; if all radiators are broken, the state will be 0.
 

### fc.RadiatorRetractable()

**Returns**: 1 if a deployable radiator may be retracted, or 0 if none may be
 retracted or no deployable radiators are installed.


 Returns 1 if at least one radiator on the vessel may be retracted or
 undeployed.
 

### fc.RadiatorUtilization()

**Returns**: Current utilization, in the range of 0 to 1.  If no active radiators are installed,
 or none are active, returns 0.


 Returns current radiator utilization as a percentage of maximum of active
 radiators.
 

### fc.SkinTemperature(bool useKelvin)

* `useKelvin`: If true, the temperature is returned in Kelvin; if false, the temperature is in Celsius.

**Returns**: Current temperature of the interior of the current IVA pod in Kelvin or Celsius.


 Returns the skin temperature of the current IVA pod.
 

### fc.ToggleRadiator()


 Deploys deployable radiators, or retracts retractable radiators.
 

***
## Time Category


 The Time section provides access to the various timers in MAS (and KSP).
 

### fc.HourOfDay(double time)

* `time`: Time in seconds (eg, `fc.UT()`).

**Returns**: The hour of the day, accounting for Kerbin time vs. Earth time.


 Returns the hour of the day (0-5.999... using the Kerbin clock, 0-23.999... using the
 Earth clock).  Fraction of the hour is retained.
 

### fc.MET()

**Returns**: Mission time, in seconds.


 Fetch the current MET (Mission Elapsed Time) for the vessel in
 seconds.
 

### fc.MinutesOfHour(double time)

* `time`: Time in seconds (eg, `fc.MET()`).

**Returns**: A number representing the minutes in the hour in the range [0, 60).


 Given a standard time in seconds, return the minutes of the hour (a
 number from 0 to 60).  Fractions of a minute are retained and negative
 values are converted to positive.
 

### fc.SecondsOfMinute(double time)

* `time`: Time in seconds (eg, `fc.MET()`).

**Returns**: A number representing the seconds in the minute in the range [0, 60).


 Given a standard time in seconds, return the seconds of the minute (the
 number from 0 to 60).  Fractions of a second are retained and negative
 values are converted to positive.
 

### fc.TimeOfDay(double time)

**Returns**: Number of seconds since the latest day began.


 Similar to `fc.HourOfDay()`, but returning the answer in seconds instead
 of hours.

 When used with `fc.UT()`, for instance, it returns the number of seconds since midnight UT.
 

### fc.TimeToAltitude(double altitude)

* `altitude`: Altitude above the datum, in meters.

**Returns**: Time in seconds until the altitude is crossed, or 0 if the orbit does not cross that altitude.


 Given an altitude in meters, return the number of seconds until the vessel
 next crosses that altitude.  If the vessel is on a hyperbolic orbit, or
 if the orbit never crosses the given altitude, return 0.0.
 

### fc.TimeToANEq()

**Returns**: Time to AN, seconds, or 0 if the orbit is hyperbolic.


 For non-hyperbolic orbits, returns time to the next equatorial
 Ascending Node.
 

### fc.TimeToANTarget()

**Returns**: Time in seconds to the next ascending node, in seconds, or 0.


 Returns the time until the next ascending node with the current target,
 provided the target is orbiting the same body as the vessel (and the target
 exists).
 

### fc.TimeToAp()

**Returns**: Time until Ap in seconds, or 0 if the time would be invalid.


 Fetch the time to the next apoapsis.  If the orbit is hyperbolic,
 or the vessel is not flying, return 0.
 

### fc.TimeToAtmosphere()

**Returns**: Time until the atmosphere boundary is crossed, in seconds; 0 for invalid times.


 Fetch the time until the vessel's orbit next enters or exits the
 body's atmosphere.  If there is no atmosphere, or the orbit does not
 cross that threshold, return 0.
 

### fc.TimeToDNEq()

**Returns**: Time in seconds to the next descending node, or 0 if the orbit is hyperbolic.


 Returns the time to the equatorial descending node, in seconds.
 

### fc.TimeToDNTarget()

**Returns**: Time in seconds to the next descending node, in seconds, or 0.


 Returns the time until the next descending node with the current target,
 provided the target is orbiting the same body as the vessel (and the target
 exists).
 

### fc.TimeToLanding()

**Returns**: Time in seconds until landing; 0 for invalid times.

**Required Mod(s)**: MechJeb


 Returns the time until the vessel lands.  If MechJeb is available and the
 landing prediction module is enabled, MechJeb's results are used.

 If the orbit does not intercept the
 surface, 0 is returned.
 

### fc.TimeToPe()

**Returns**: Time until the next Pe in seconds, or 0 if the time would
 be invalid.  May return a negative number in hyperbolic orbits.


 Fetch the time to the next periapsis.  If the vessel is not
 flying, the value will be zero.  If the vessel is on a hyperbolic
 orbit, and it has passed the periapsis already, the value will
 be negative.
 

### fc.TimeToSoI()

**Returns**: Time until transition in seconds; 0 if the orbit does not cross a
 Sphere of Influence.


 Returns the number of seconds until the vessel's orbit transitions to
 another sphere of influence (leaving the current one and entering another).
 

### fc.UT()

**Returns**: Universal Time, in seconds.


 Fetch the current UT (universal time) in seconds.
 

### fc.WarpRate()

**Returns**: 1 for normal speed, larger values for various warps.


 Returns the current time warp multiplier.
 

***
## Vessel Info Category


 The Vessel Info group contains non-flight information about the vessel (such
 as vessel name, type, etc.).
 

### fc.VesselName()


 Returns the name of the vessel.
 

### fc.VesselType()


 Returns a string naming the type of vessel.
 

***
*This documentation was automatically generated from source code at 21:13 UTC on 28/Jun/2017.*


#MASFlightComputerProxy.cs

*This documentation is automatically generated from source code.*

###fc.PseudoLog10(double sourceValue)


 Apply a log10-like curve to the value.
 

###fc.Remap(double value, double bound1, double bound2, double map1, double map2)


 Remaps 'value' from the range ['bound1', 'bound2'] to the range
 ['map1', 'map2'].
 

###fc.Vector2(double x, double y)


 Returns a Vector2 proxy object initialized to the specified parameters.
 

###fc.Abort()


 Trigger the Abort action group.
 

###fc.GetAbort()


 Returns 1 if the Abort action has been triggered.
 

###fc.ActionGroupHasActions(double groupID)


 Returns 1 if at least one action is associated with the action
 group.  0 otherwise.
 

###fc.GetActionGroup(double groupID)


 Get the current state of the specified action group.
 

###fc.SetActionGroup(double groupID, bool active)


 Set the specified action group to the requested state.
 

###fc.ToggleActionGroup(double groupID)


 Toggle the action group.
 

###fc.Altitude()


 Returns the vessel's altitude above the datum (sea level where
 applicable), in meters.
 

###fc.AltitudeAtmospheric()


 Returns altitude above datum (or sea level) for vessels in an
 atmosphere.  Returns 0 otherwise.  Altitude in meters.
 

###fc.AltitudeBottom()


 Returns the distance from the lowest point of the craft to the
 surface of the planet.  Ocean is treated as surface for this
 purpose.  Precision reporting sets in at 500m (until then, it
 reports the same as GetTerrainAltitude(false)).  Distance in
 meters.
 

###fc.AltitudeTerrain(bool ignoreOcean)


 Returns the height above the terrain, optionally treating the ocean
 surface as ground.  Altitude in meters.
 

###fc.TerrainHeight()


 Returns the terrain height relative to the planet's datum (sea
 level or equivalent).  Height in meters.
 

###fc.AtmosphereDepth()


 Returns the atmospheric depth as reported by the KSP atmosphere
 gauge, a number ranging between 0 and 1.
 

###fc.AtmosphereTop()


 Returns the altitude of the top of atmosphere, or 0 if there is no
 atmo.  Altitude in meters.
 

###fc.AtmosphericDensity()


 Returns the atmospheric density.
 

###fc.DynamicPressure()


 Returns the current dynamic pressure on the vessel in kPa.  If FAR
 is installed, this variable uses FAR's computation instead.
 

###fc.HasAtmosphere()


 Returns 1 if the body the vessel is orbiting has an atmosphere.
 

###fc.StaticPressureAtm()


 Returns the static atmospheric pressure in standard atmospheres.
 

###fc.StaticPressureKPa()


 Returns the static atmospheric pressure in kiloPascals.
 

###fc.BrakesHasActions()


 Returns 1 if the brakes action group has at least one action assigned to it.
 

###fc.GetBrakes()


 Returns the current state of the Brakes action group
 

###fc.SetBrakes(bool active)


 Set the brakes to the specified state.
 

###fc.ToggleBrakes()


 Toggle the state of the brakes.
 

###fc.ControlNeutral()


 Returns 1 when roll/translation controls are near neutral.
 

###fc.StickPitch()


 Returns the current pitch control state.
 

###fc.StickRoll()


 Returns the current roll control state.
 

###fc.StickTranslationX()


 Returns the current X translation state.
 

###fc.StickTranslationY()


 Returns the current Y translation state.
 

###fc.StickTranslationZ()


 Returns the current Z translation state.
 

###fc.StickYaw()


 Returns the current yaw control state.
 

###fc.Docked()


 Return 1 if the dock is attached to something (either in-flight
 docking or attached in the VAB); return 0 otherwise.
 

###fc.DockReady()


 Return 1 if the dock is ready; return 0 otherwise.
 

###fc.Undock()


 Undock / detach (if pre-attached) the active docking node.
 

###fc.CurrentFuelFlow()


 Returns the current fuel flow in grams/second
 

###fc.CurrentIsp()


 Return the current specific impulse in seconds.
 

###fc.CurrentThrust(bool useThrottleLimits)


 Returns the current thrust output, from 0.0 to 1.0.
 

###fc.CurrentThrustkN()


 Returns the current thrust in kiloNewtons
 

###fc.CurrentTWR()


 Returns the current thrust-to-weight ratio.
 

###fc.EngineCount()


 Returns a count of the number of engines tracked.
 

###fc.EngineFlameout()


 Returns 1 if any active engines are in a flameout condition.
 

###fc.GetEnginesEnabled()


 Returns 1 if at least one engine is enabled.
 

###fc.GetGimbalsLocked()


 Returns 1 if at least one active gimbal is locked.
 

###fc.GetThrottle()


 Returns the current main throttle setting, from 0.0 to 1.0.
 

###fc.MaxFuelFlow()


 Returns the maximum fuel flow in grams/second
 

###fc.MaxIsp()


 Returns the maximum specific impulse in seconds.
 

###fc.MaxThrustkN(bool useThrottleLimits)


 Returns the maximum thrust in kN for the current altitude.
 

###fc.MaxTWR()


 Returns the maximum thrust-to-weight ratio.
 

###fc.ToggleEnginesEnabled()


 Turns on/off engines for the current stage
 

###fc.ToggleGimbalLock()


 Toggles gimbal lock on/off for the current stage.
 

###fc.VesselLanded()


 Returns 1 if the vessel is in a landed state (LANDED, SPLASHED,
 or PRELAUNCH); 0 otherwise
 

###fc.VesselFlying()


 Returns 1 if the vessel is in a flying state (FLYING, SUB_ORBITAL,
 ORBITING, ESCAPING, DOCKED).
 

###fc.VesselSituation()


 Returns the vessel's situation, based on the KSP variable:
 0 - LANDED
 1 - SPLASHED
 2 - PRELAUNCH
 3 - FLYING
 4 - SUB_ORBITAL
 5 - ORBITING
 6 - ESCAPING
 7 - DOCKED
 

###fc.GearHasActions()


 Returns 1 if there are actions assigned to the landing gear AG.
 

###fc.GetGear()


 Returns 1 if the landing gear action group is active.
 

###fc.SetGear(bool active)


 Set the landing gear action group to the specified state.
 

###fc.ToggleGear()


 Toggle the landing gear action group
 

###fc.LightsHasActions()


 Returns 1 if the Lights action group has at least one action assigned to it.
 

###fc.GetLights()


 Returns 1 if the Lights action group is active.
 

###fc.SetLights(bool active)


 Set the state of the lights action group.
 

###fc.ToggleLights()


 Toggle the lights action group.
 

###fc.ClearManeuverNode()


 Clear all scheduled maneuver nodes.
 

###fc.ManeuverNodeDV()


 Delta-V of the scheduled node, or 0 if there is no node.
 

###fc.ManeuverNodeExists()


 Returns 1 if there is a valid maneuver node; 0 otherwise
 

###fc.ManeuverNodeTime()


 Returns time in seconds until the maneuver node; 0 if no node is
 valid.
 

###fc.Mass(bool wetMass)


 Returns the mass of the vessel
 

###fc.Conditioned(bool value)


 Applies some "realism" conditions to the variable to cause it to
 return zero under two general conditions:

 1) When there is no power available (the config-file-specified
 power variable is below 0.0001), or

 2) The craft is under high g-loading.  G-loading limits are defined
 in the per-pod config file.  When these limits are exceeded, there
 is a chance (also defined in the config file) of the variable being
 interrupted.  This chance increases as the g-forces exceed the
 threshold using a square-root curve.
 

###fc.Conditioned(double value)


 Applies some "realism" conditions to the variable to cause it to
 return zero under two general conditions:

 1) When there is no power available (the config-file-specified
 power variable is below 0.0001), or

 2) The craft is under high g-loading.  G-loading limits are defined
 in the per-pod config file.  When these limits are exceeded, there
 is a chance (also defined in the config file) of the variable being
 interrupted.  This chance increases as the g-forces exceed the
 threshold using a square-root curve.
 

###fc.HoursPerDay()


 Returns the number of hours per day.
 

###fc.KerbinTime()


 Returns 1 if KSP is configured for the Kerbin calendar (6 hour days);
 returns 0 for Earth days (24 hour).
 

###fc.LogMessage(string message)


 Log messages to the KSP.log.  Messages will be prefixed with
 [MASFlightComputerProxy].
 

###fc.RecoverVessel()


 Recover the vessel if it is recoverable.
 

###fc.VesselRecoverable()


 Returns 1 if the vessel is recoverable, 0 otherwise.
 

###fc.Apoapsis()


 Returns the orbit's apoapsis (from datum) in meters.
 

###fc.Eccentricity()


 Return the eccentricity of the orbit.
 

###fc.NextSoI()


 Returns 1 if the next SoI change is an 'encounter', -1 if it is an
 'escape', and 0 if the orbit is not changing SoI.
 

###fc.Periapsis()


 Returns the orbits periapsis (from datum) in meters.
 

###fc.Heading()


 Return heading relative to the surface in degrees [0, 360)
 

###fc.Pitch()


 Return pitch relative to the surface [-90, 90]
 

###fc.PitchAntiNormal()


 Pitch of the vessel relative to the orbit anti-normal vector.
 

###fc.PitchAntiTarget()


 Pitch of the vessel relative to the vector pointing away from the target.
 

###fc.PitchDockingAlignment()


 Returns the pitch component of the angle between a target docking
 port and a reference (on Vessel) docking port; 0 if the target is
 not a docking port or if the reference transform is not a docking
 port.
 

###fc.PitchManeuver()


 Pitch of the vessel relative to the next scheduled maneuver vector.
 

###fc.PitchNormal()


 Pitch of the vessel relative to the orbit normal vector.
 

###fc.PitchRate()


 Returns the pitch rate of the vessel in degrees/sec
 

###fc.PitchPrograde()


 Pitch of the vessel relative to the orbital prograde vector.
 

###fc.PitchRadialIn()


 Pitch of the vessel relative to the orbital Radial In vector.
 

###fc.PitchRadialOut()


 Pitch of the vessel relative to the orbital Radial Out vector.
 

###fc.PitchRetrograde()


 Pitch of the vessel relative to the orbital retrograde vector.
 

###fc.PitchSurfacePrograde()


 Pitch of the vessel relative to the surface prograde vector.
 

###fc.PitchSurfaceRetrograde()


 Pitch of the vessel relative to the surface retrograde vector.
 

###fc.PitchTarget()


 Pitch of the vessel relative to the vector pointing at the target.
 

###fc.PitchTargetPrograde()


 Pitch of the vessel relative to the target relative prograde vector.
 

###fc.PitchTargetRetrograde()


 Pitch of the vessel relative to the target relative retrograde vector.
 

###fc.ReferenceTransformType()


 Returns a number identifying what the current reference transform is:
 1: The current IVA pod (if in IVA)
 2: A command pod or probe control part.
 3: A docking port
 4: A Grapple Node (Claw)
 0: Unknown.
 

###fc.Roll()


 Return roll relative to the surface. [-180, 180]
 

###fc.RollDockingAlignment()


 Returns the roll angle between the vessel's reference transform and a targeted docking port.
 If the target is not a docking port, returns 0;
 

###fc.RollRate()


 Returns the roll rate of the vessel in degrees/sec
 

###fc.YawAntiNormal()


 Yaw of the vessel relative to the orbit's anti-normal vector.
 

###fc.YawAntiTarget()


 Yaw of the vessel relative to the vector pointing away from the target.
 

###fc.YawDockingAlignment()


 Returns the yaw angle between the vessel's reference transform and a targeted docking port.
 If the target is not a docking port, returns 0;
 

###fc.YawManeuver()


 Yaw of the vessel relative to the next scheduled maneuver vector.
 

###fc.YawNormal()


 Yaw of the vessel relative to the orbit's normal vector.
 

###fc.YawRate()


 Returns the yaw rate of the vessel in degrees/sec
 

###fc.YawPrograde()


 Yaw of the vessel relative to the orbital prograde vector.
 

###fc.YawRadialIn()


 Yaw of the vessel relative to the radial in vector.
 

###fc.YawRadialOut()


 Yaw of the vessel relative to the radial out vector.
 

###fc.YawRetrograde()


 Yaw of the vessel relative to the orbital retrograde vector.
 

###fc.YawSurfacePrograde()


 Yaw of the vessel relative to the surface prograde vector.
 

###fc.YawSurfaceRetrograde()


 Yaw of the vessel relative to the surface retrograde vector.
 

###fc.YawTarget()


 Yaw of the vessel relative to the vector pointing at the target.
 

###fc.YawTargetPrograde()


 Yaw of the vessel relative to the target relative prograde vector.
 

###fc.YawTargetRetrograde()


 Yaw of the vessel relative to the target relative retrograde vector.
 

###fc.Period(double period)


 Returns 0 or 1, changing at the specified frequency
 

###fc.AddPersistent(string persistentName, double amount)


 Add an amount to a persistent (converting it to numeric as needed).
 

###fc.AddPersistentClamped(string persistentName, double amount, double minValue, double maxValue)


 Add an amount to a persistent, converting it to a number if needed,
 and clamp the result between 'minValue' and 'maxValue'
 

###fc.AddPersistentWrapped(string persistentName, double amount, double minValue, double maxValue)


 Add an amount to a persistent, converting to a number if needed,
 and wrap the value between 'minValue' and 'maxValue'
 

###fc.AppendPersistent(string persistentName, string addon, double maxLength)


 Append the string 'addon' to the persistent variable 'persistentName', but
 only up to the specified maximum length.  If the persistent does not exist,
 it is created.  If it is a numeric value, it is converted to a string.
 

###fc.GetPersistent(string persistentName)


 Return the persistent value (as a string or number, depending on
 its current state).
 

###fc.GetPersistentAsNumber(string persistentName)


 Return the persistent value as a number.  If it does not exist, or
 it can not be converted to a number, return 0.
 

###fc.SetPersistent(string persistentName, object value)


 Set a persistent to either a string or numeric value.
 

###fc.TogglePersistent(string persistentName)


 Toggle a persistent between 0 and 1 (converting it to a number if
 needed).
 

###fc.LandingAltitude()


 Returns the predicted altitude of landing.  Automatically uses
 MechJeb if its landing computer is active; otherwise it uses the
 less-accurate built-in Avionics Systems predictor.
 

###fc.LandingLatitude()


 Returns the predicted latitude of landing.  Automatically uses
 MechJeb if its landing computer is active; otherwise it uses the
 less-accurate built-in Avionics Systems predictor.
 

###fc.LandingLongitude()


 Returns the predicted longitude of landing.  Automatically uses
 MechJeb if its landing computer is active; otherwise it uses the
 less-accurate built-in Avionics Systems predictor.
 

###fc.LandingPredictorActive()


 Returns 1 if landing predictions are valid.  Automatically selects
 MechJeb if its landing computer is active.
 

###fc.Latitude()


 Return the vessel's latitude.
 

###fc.Longitude()


 Return the vessel's longitude.
 

###fc.AlternatorCount()


 Returns the number of alternators on the vessel.
 

###fc.AlternatorOutput()


 Returns the net output of the alternators.
 

###fc.FuelCellCount()


 Returns the number of fuel cells on the vessel.
 

###fc.FuelCellOutput()


 Returns the net output of installed fuel cells.
 

###fc.GeneratorCount()


 Returns the number of generators on the vessel.
 

###fc.GeneratorOutput()


 Returns the net output of installed generators.
 

###fc.GetFuelCellActive()


 Returns 1 if at least one fuel cell is enabled; 0 otherwise.
 

###fc.SolarPanelCount()


 Returns the number of solar panels on the vessel.
 

###fc.SolarPanelDamaged()


 Returns 1 if all solar panels are damaged.
 

###fc.SolarPanelDeployable()


 Returns 1 if at least one solar panel may be deployed.
 

###fc.SolarPanelMoving()


 Returns 1 if at least one solar panel is moving.
 

###fc.SolarPanelOutput()


 Returns the net output of installed solar panels.
 

###fc.SolarPanelPosition()


 Returns a number representing deployable solar panel position:
 0 = Broken
 1 = Retracted
 2 = Retracting
 3 = Extending
 4 = Extended

 If there are multiple panels, the first non-broken panel's state
 is reported; if all panels are broken, the state will be 0.
 

###fc.SolarPanelRetractable()


 Returns 1 if at least one solar panels is retractable.
 

###fc.ToggleFuelCellActive()


 Toggles fuel cells from off to on or vice versa.
 

###fc.ToggleSolarPanel()


 Deploys / undeploys solar panels.
 

###fc.RadarActive()


 Returns 1 if any radars are turned on; 0 otherwise.
 

###fc.RadarCount()


 Returns the number of radar modules available on the vessel.
 

###fc.ToggleRadar()


 Toggle any installed radar from active to inactive.
 

###fc.Random()


 Return a random number in the range of [0, 1]
 

###fc.RandomNormal(double mean, double stdDev)


 Return an approximation of a normal distribution with a mean and
 standard deviation as specified.  The actual result falls in the
 range of (-7, +7) for a standard deviation of 1.
 

###fc.RCSHasActions()


 Returns 1 if the RCS action group has any actions attached to it.
 

###fc.GetRCS()


 Returns 1 if RCS is on, 0 otherwise.
 

###fc.SetRCS(bool active)


 Set the state of RCS.
 

###fc.ToggleRCS()


 Toggle RCS off-to-on or vice versa.
 

###fc.PowerCurrent()


 Returns the current level of available power for the designated
 "Power" resource;by default, this is ElectricCharge.
 

###fc.PowerDelta()


 Returns the rate of change in available power (units/sec) for the
 designated "Power" resource; by default, this is ElectricCharge.
 

###fc.PowerMax()


 Returns the maximum capacity of the resource defined as "power" in
 the config.  By default, this is ElectricCharge.
 

###fc.PowerPercent()


 Returns the current percentage of maximum capacity of the resource
 designated as "power" - in a stock installation, this would be
 ElectricCharge.
 

###fc.ResourceCount()


 Returns the total number of resources found on this vessel.
 

###fc.ResourceCurrent(double resourceId)


 Returns the current amount of the Nth resource from a name-sorted
 list of resources.
 

###fc.ResourceCurrent(string resourceName)


 Return the current amount of the named resource, or zero if the
 resource does not exist.
 

###fc.ResourceDelta(double resourceId)


 Returns the instantaneous change-per-second of the Nth resource,
 or zero if the Nth resource is invalid.
 

###fc.ResourceDelta(string resourceName)


 Returns the instantaneous change-per-second of the resource, or
 zero if the resource wasn't found.
 

###fc.ResourceDensity(double resourceId)


 Returns the density of the Nth resource, or zero if it is invalid.
 

###fc.ResourceDensity(string resourceName)


 Returns the density of the named resource, or zero if it wasn't found.
 

###fc.ResourceExists(double resourceId)


 Returns 1 if resourceId is valid (there is a resource with that
 index on the craft).
 

###fc.ResourceExists(string resourceName)


 Returns 1 if the named resource is valid (the vessel has storage for
 that resource).
 

###fc.ResourceMass(double resourceId)


 Returns the current mass of the Nth resource.
 

###fc.ResourceMass(string resourceName)


 Returns the mass of the current resource supply
 in (units).
 

###fc.ResourceMassMax(double resourceId)


 Returns the maximum mass of the Nth resource.
 

###fc.ResourceMassMax(string resourceName)


 Returns the maximum mass of the resource in (units).
 

###fc.ResourceMax(double resourceId)


 Returns the maximum quantity of the Nth resource.
 

###fc.ResourceMax(string resourceName)


 Return the maximum capacity of the resource, or zero if the resource
 doesn't exist.
 

###fc.ResourceName(double resourceId)


 Returns the name of the Nth resource, or an empty string if it doesn't
 exist.
 

###fc.ResourcePercent(double resourceId)


 Returns the amount of the Nth resource remaining as a percentage in
 the range [0, 1].
 

###fc.ResourcePercent(string resourceName)


 Returns the amount of the resource remaining as a percentage in the
 range [0, 1].
 

###fc.ResourceStageCurrent(double resourceId)


 Returns the current amount of the Nth resource in the current stage.
 

###fc.ResourceStageCurrent(string resourceName)


 Returns the amount of the resource remaining in the current stage.
 

###fc.ResourceStageMax(double resourceId)


 Returns the max amount of the Nth resource in the current stage.
 

###fc.ResourceStageMax(string resourceName)


 Returns the maximum amount of the resource in the current stage.
 

###fc.ResourceStagePercent(double resourceId)


 Returns the max amount of the Nth resource in the current stage.
 

###fc.ResourceStagePercent(string resourceName)


 Returns the maximum amount of the resource in the current stage.
 

###fc.VesselPowered()


 Returns 1 when there is at least 0.0001 units of power available
 to the craft.  By default, 'power' is the ElectricCharge resource,
 but users may change that in the MAS config file.
 

###fc.GetPrecisionMode()


 Returns 1 if the vessel is in precision control mode, 0 otherwise
 

###fc.GetSAS()


 Returns 1 if SAS is on, 0 otherwise.
 

###fc.GetSASMode()


 Returns a number representing the SAS mode:
 0 = StabilityAssist
 1 = Prograde
 2 = Retrograde
 3 = Normal
 4 = Anti-Normal
 5 = Radial In
 6 = Radial Out
 7 = Target
 8 = Anti-Target
 9 = Maneuver Node
 

###fc.GetSASModeAntiNormal()


 Returns 1 if SAS is currently set for anti-normal.
 

###fc.GetSASModeAntiTarget()


 Returns 1 if SAS is currently set for anti-target.
 

###fc.GetSASModeManeuver()


 Returns 1 if SAS is currently set for maneuver.
 

###fc.GetSASModeNormal()


 Returns 1 if SAS is currently set for normal.
 

###fc.GetSASModePrograde()


 Returns 1 if SAS is currently set for prograde.
 

###fc.GetSASModeRadialIn()


 Returns 1 if SAS is currently set for radial in.
 

###fc.GetSASModeRadialOut()


 Returns 1 if SAS is currently set for radial out.
 

###fc.GetSASModeRetrograde()


 Returns 1 if SAS is currently set for retrograde.
 

###fc.GetSASModeStabilityAssist()


 Returns 1 if SAS is currently set for stability assist.
 

###fc.GetSASModeTarget()


 Returns 1 if SAS is currently set for target +.
 

###fc.GetSASSpeedMode()


 Return the current speed display mode: 1 for orbit, 0 for surface,
 and -1 for target.
 

###fc.SASHasActions()


 Returns 1 if the SAS action group has actions assigned to it.
 

###fc.SetSAS(bool active)


 Set the SAS state to on or off per the parameter.
 

###fc.SetSASModeAntiNormal()


 Sets SAS mode to anti-normal.
 

###fc.SetSASModeAntiTarget()


 Sets SAS mode to anti-target.
 

###fc.SetSASModeManeuver()


 Sets SAS mode to maneuver.
 

###fc.SetSASModeNormal()


 Sets SAS mode to normal.
 

###fc.SetSASModePrograde()


 Sets SAS mode to prograde.
 

###fc.SetSASModeRadialIn()


 Sets SAS mode to radial in.
 

###fc.SetSASModeRadialOut()


 Sets SAS mode to radial out.
 

###fc.SetSASModeRetrograde()


 Sets SAS mode to retrograde.
 

###fc.SetSASModeStabilityAssist()


 Sets SAS mode to stability assist.
 

###fc.SetSASModeTarget()


 Sets SAS mode to target +.
 

###fc.TogglePrecisionMode()


 Toggle precision control mode
 

###fc.ToggleSAS()


 Toggles SAS on-to-off or vice-versa
 

###fc.ToggleSASSpeedMode()


 Toggles the SAS speed mode.
 

###fc.UpdateSASModeToggleButtons(VesselAutopilot.AutopilotMode newMode)


 Internal method to update the mode buttons in the UI.
 TODO: Radial Out / Radial In may be backwards (either in the display,
 or in the enums).
 

###fc.ApproachSpeed()


 Returns the approach speed (the rate of closure directly towards
 the target).  Returns 0 if there's no target or all relative
 movement is perpendicular to the approach direction.
 

###fc.EquivalentAirspeed()


 Compute equivalent airspeed.

 https://en.wikipedia.org/wiki/Equivalent_airspeed
 

###fc.GForce()


 Returns the magnitude g-forces currently affecting the craft, in gees.
 

###fc.HorizontalSpeed()


 Measure of the surface speed of the vessel after removing the
 vertical component, in m/s.
 

###fc.IndicatedAirspeed()


 Returns the indicated airspeed in m/s.
 

###fc.OrbitSpeed()


 Return the orbital speed of the vessel in m/s
 

###fc.SpeedDisplayMode()


 Returns +1 if the KSP automatic speed display is set to "Orbit",
 +0 if it's "Surface", and -1 if it's "Target".
 

###fc.SurfaceForwardSpeed()


 Returns the component of surface velocity relative to the nose of
 the craft, in m/s.  If the vessel is near vertical, the 'forward'
 vector is treated as the vector that faces 'down' in a horizontal
 cockpit configuration.
 

###fc.SurfaceLateralSpeed()


 Returns the lateral (right/left) component of surface velocity in
 m/s.  This value could become zero at extreme roll orientations.
 Positive values are to the right, negative to the left.
 

###fc.SurfaceSpeed()


 Return the surface-relative speed of the vessel in m/s.
 

###fc.TargetSpeed()


 Target-relative speed in m/s.  0 if no target.
 

###fc.VerticalSpeed()


 Returns the vertical speed of the vessel in m/s.
 

###fc.CurrentStage()


 Returns the current stage.
 

###fc.GetStageLocked()


 Returns 1 if staging is locked, 0 otherwise.
 

###fc.SetStageLocked(bool locked)


 Sets stage locking to the specified setting (true or false).
 

###fc.Stage()


 Activate the next stage.
 

###fc.StageReady()


 Can the vessel stage?
 

###fc.ToggleStageLocked()


 Toggle the stage lock on or off.  Returns the new state.
 

###fc.ClearTarget()


 Clears any targets being tracked.
 

###fc.TargetAngle()


 Returns the raw angle between the target and the nose of the vessel,
 or 0 if there is no target.
 

###fc.TargetDistance()


 Returns the distance to the current target in meters, or 0 if there is no target.
 

###fc.TargetDistanceX()


 Returns the displacement between the target vessel and the reference
 transform on the horizontal (reference-transform relative) plane in
 meters, with target to the right = +X and left = -X.
 

###fc.TargetDistanceY()


 Returns the displacement between the target vessel and the reference
 transform on the vertical (rt-relative) plane in meters, with target
 up = +Y and down = -Y.
 

###fc.TargetDistanceZ()


 Returns the displacement between the target vessel and the reference
 transform on the Z (fore/aft) axis in meters, with target ahead = +Z
 and behind = -Z
 

###fc.TargetIsVessel()


 Returns 1 if the target is a vessel (vessel or Docking Port); 0 otherwise.
 

###fc.TargetLatLonValid()


 Returns whether the latitude / longitude of the target are
 currently valid.  Only vessels, docking ports, and position
 targets will have valid lat/lon.
 

###fc.TargetAltitude()


 Returns the altitude of the target, or 0 if there is no target.
 

###fc.TargetLatitude()


 Returns the target latitude for targets that have valid latitudes
 (vessel, docking port, position targets).
 

###fc.TargetLongitude()


 Returns the target longitude for targets that have valid longitudes
 (vessel, docking port, position targets).
 

###fc.TargetName()


 Returns the name of the current target, or an empty string if there
 is no target.
 

###fc.TargetType()


 Returns a number identifying the target type.  Valid results are
 0: No target
 1: Target is a Vessel
 2: Target is a Docking Port
 3: Target is a Celestial Body
 4: Target is a Waypoint
 5: Target is an asteroid (not implemented)
 

###fc.MET()


 Return the current MET (Mission Elapsed Time) for the vessel in
 seconds.
 

###fc.UT()


 Return the current UT (universal time) in seconds.
 


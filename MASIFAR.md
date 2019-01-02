# MASIFAR.cs


 MASIFAR is the AvionicsSystems interface with Ferram Aerospace Research (FAR).

 **NOTE:** As of KSP 1.5.0 / MAS v0.90.0, FAR is not supported.  Until an official
 FAR release is made available so that MAS can verify its interface with FAR,
 the MASIFAR module will always behave like FAR is not installed.
 

### far.AngleOfAttack()

**Returns**: Angle of attack in degrees.


 Returns the vessel's angle of attack.
 

### far.Available()


 Returns 1 if FAR is installed and available on this craft, 0 if it
 is not available.
 

### far.CoeffBallistic()


 Return the ballistic coefficient for this vessel.
 

### far.CoeffDrag()


 Return the coefficient of drag for this vessel.
 

### far.CoeffLift()


 Return the coefficient of lift for this vessel.
 

### far.DecreaseFlapSetting()

**Returns**: 1 if flap settings were decreased, 0 otherwise.


 Reduce flap setting one step, unless flaps are already at 0.
 

### far.DragForce()

**Returns**: Drag force in kN.


 Return the total force applied to the vessel due to drag.
 

### far.DynamicPressure()


 Returns the current dynamic pressure in kPa.
 

### far.GetFlapSetting()

**Returns**: 0 (no flaps) through 3 (maximum flaps).


 Returns the current flap setting for the vessel.
 

### far.GetSpoilerSetting()


 Returns 1 if spoilers are deployed, 0 otherwise.
 

### far.IncreaseFlapSetting()

**Returns**: 1 if flap settings were increased, 0 otherwise.


 Increase flap setting one step, unless flaps are already at 3.
 

### far.LiftForce()

**Returns**: Lift force in kN.


 Return the total force applied to the vessel due to lift.
 

### far.RefArea()


 Return the RefArea for this vessel.
 

### far.SetSpoilers(bool newState)

* `newState`: true to deploy spoilers, false to retract spoilers.

**Returns**: 1 if the spoiler state changed, 0 otherwise.


 Deploy or retract spoilers.
 

### far.Sideslip()

**Returns**: Sideslip in degrees.


 Returns the sideslip of the vessel.
 

### far.SpecFuelConsumption()


 Returns the thrust specific fuel consumption of the vessel.
 

### far.StallFraction()


 Returns the stall fraction for this vessel.
 

### far.TerminalVelocity()

**Returns**: Terminal velocity in m/s.


 Returns an estimate of the terminal velocity for the current vessel.
 

***
*This documentation was automatically generated from source code at 14:07 UTC on 27/Dec/2018.*


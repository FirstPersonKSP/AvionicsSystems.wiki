# MASIVTOL.cs


 MASIVTOL is the AvionicsSystems interface with the Wild Blue Industries VTOL manager.
 

### vtol.Available()


 Indicates whether the Wild Blue Industries VTOL manager mod is available.
 

### vtol.ChangeVerticalSpeed(double amount)


 Increase (positive amount) or decrease (negative amount) the
 commanded vertical speed in m/s.
 

### vtol.GetEnginesActive()

**Returns**: 1 if engines are active, otherwise 0.


 Returns 1 if the engines managed by the VTOL manager are active, or 0 if they are
 shut down, or if there are no managed engines.
 

### vtol.GetHover()


 Returns 1 if the VTOL manager reports that this vessel is in hover mode.  Returns 0 otherwise.
 

### vtol.GetThrustMode()


 Returns the current thrust mode for the VTOL engines.  If none are
 available, returns 1 (forward).

 Valid return values:
 * -1: Reverse Thrust
 * 0: VTOL Thrust
 * 1: Forward Thrust
 

### vtol.GetVerticalSpeed()


 Returns the commanded vertical speed in m/s.
 

### vtol.KillVerticalSpeed()


 Set the commanded vertical speed to zero.
 

### vtol.SetThrustMode(double mode)

**Returns**: 1 if the mode was changed, 0 if it was not


 Set the VTOL manager thrust mode.  Valid settings are:
 * -1: Reverse Thrust
 * 0: VTOL Thrust
 * 1: Forward Thrust
 

### vtol.ToggleEngines()

**Returns**: 1 if engines toggled, 0 if there is no manager.


 Toggles engines managed by the VTOL manager.

 Note that these engines are also reported and controlled through the
 standard `fc` engine interface, so it is possible to switch them on
 and off through both.
 

### vtol.ToggleHover()


 Toggles VTOL hover mode.
 

***
*This documentation was automatically generated from source code at 12:31 UTC on 5/Jun/2018.*


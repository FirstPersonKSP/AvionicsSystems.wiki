This page breaks down one of the ASET_Props MAS conversions I wrote, with some explanation of what the script does, and why I wrote it that way.  It may or may not be the optimal implementation.  Please refer to AvionicsSystems/ASET_Props/ARRT/ARRT.lua in the dev build (it is not on GitHub).

## The ARRT
The ARRT instrument consists of two vertical strip displays - one displays altitude or range, the other displays the altitude or range rate (vertical speed or closure rate).  There are two separate toggle switches, one which is master power for the instrument.  The other is a mode toggle.  There is also a flag indicator used to indicate that the current ARRT mode is invalid.

Most of the instrument is self-contained.  The one external persistent variable is "Backlight", which is the pod's global instrument backlight setting.

##Goal

My goal with ARRT.lua was to minimize the number of persistent variables that needed to be accessed every update, since a persistent variable entails some overhead, and accessing it in a Lua script means not taking advantage of variable caching in MAS.  To do this, the ARRT script keeps track of a handful of boolean variables, which are less expensive to access than the persistents.

###Local Variables

```Lua
local arrtInitialized = false

local arrtOn = false
local arrtRangeMode = false
local arrtEnable = false
```

There are four boolean variables defined in the 'global' scope of the file.  They are defined as 'local' to prevent other scripts from accessing them, since they are only needed within this script file.

`arrtInitialized` is used to make sure that the script queries persistents when the craft is loaded.  Without it, the other variables will always be 'false' until a switch is hit (they won't remember how they were set last time they were used).

`arrtOn` keeps track of whether the master switch is set to 'ON' or 'OFF'.

`arrtRangeMode` indicates whether the ARRT is in Range mode (when 'true') or Altitude mode (when 'false').

`arrtEnable` indicates whether the ARRT is enabled - that is, is it 'ON' and is the current mode valid?

###ASET_ARRTError()

`ASET_ARRTError()` is the main functional element of this script.  It does all of the important work, and it makes all of the decisions regarding the ARRT's state.  The script is structured like this so that all of the decisions regarding the state of the prop are made every FixedUpdate, when the function `ASET_ARRTError()` is called by the ARRT Error flag prop.  If someone added an ARRT, but did not include the error flag, the ARRT would not function.  Really, any of the functions could have contained the functional script - placing it in `ASET_ARRTError()` was arbitrary.

The function consists of two main functional blocks: Initialization and State.

####Initialization

```Lua
	if arrtInitialized == false then
		arrtInitialized = true

		local switchOn = fc.GetPersistentAsNumber("ARRT_On")
		if switchOn > 0 then
			arrtOn = true
		end

		local modeSetting = fc.TogglePersistent("ARRT_Mode")
		if modeSetting > 0 then
			arrtRangeMode = true
		end
	end
```

The Initialization block is used to restore ARRT state when the vessel is loaded.  It only needs to be executed once per Flight session, so we use the `arrtInitialized` variable to prevent it from running multiple times and slowing down the update.  In this block, we change the persistent variables "ARRT_On" and "ARRT_Mode", and set our local `arrtOn` and `arrtRangeMode` variables appropriately.  In addition, we set `arrtInitialized` to true to prevent repeated execution of this block of code.

####State

```Lua
	if arrtOn == true then

		arrtEnable = true
		if arrtRangeMode == true then
			-- Range / Range-Rate mode requires a vessel / docking port
			if fc.TargetIsVessel() < 1 then
				arrtEnable = false
			end
		else
			-- Altitude / Altitude-Rate mode requires an altitude < 6500m.
			if fc.AltitudeTerrain(false) > 6500 then
				arrtEnable = false
			end
		end
		
		if arrtEnable == false then
			return 1
		else
			return 0
		end
	else
		arrtEnable = false
	end

	return 0
```

This block controls the behavior of the prop.  If the `arrtOn` local variable is true, then the instrument has been switched on, and we need to determine whether it is in a valid mode.  We assume it is a valid mode (`arrtEnable = true`), and then we verify our decision.

If the instrument is set to range/range rate mode (`if arrtRangeMode == true`), the vessel must be targeting another vessel or a docking port .  If it isn't (`if fc.TargetIsVessel() < 1`), then we're in an invalid mode and `arrtRangeMode = false`.

If the instrument is set to altitude/altitude rate mode (`else` in that block), then we must be below 6,500 meters (an arbitrary height to disable the instrument at high altitudes).  If we're not that low (`fc.AltitudeTerrain(false) > 6500`), then once more we're in an invalid mode.

Finally, after determining if the instrument is in a valid mode, we determine what to return as a result - if `arrtEnable == false`, we return 1 to indicate that the ARRT is in an error state.  Otherwise, we return 0.

The case for when the instrument is off is much simpler - `arrtEnable = false`, and we return 0 to indicate "no error".

###Instrument Lighting

Main instrument lighting is only enabled when the instrument is on and not in an error state:

```Lua
function ARRT_Backlight()
	if arrtEnable == true then
		return fc.Conditioned(fc.GetPersistentAsNumber("Backlight"))
	else
		return 0
	end
end
```

Mode-specific lights (the ALT / RANGE text) are visible when the instrument is enabled and the appropriate mode is selected:
```Lua
function ARRT_AltitudeMode()
	if arrtEnable == true and arrtRangeMode == false then
		return fc.Conditioned(fc.GetPersistentAsNumber("Backlight"))
	else
		return 0
	end
end

function ARRT_RangeMode()
	if arrtEnable == true and arrtRangeMode == true then
		return fc.Conditioned(fc.GetPersistentAsNumber("Backlight"))
	else
		return 0
	end
end
```

###Data Selection and Display

```Lua
function ARRT_Range()
	if arrtEnable == true then
		if arrtRangeMode == true then
			return fc.TargetDistance()
		else
			return fc.AltitudeTerrain(false)
		end
	else
		return 0
	end
end
```

This function controls the data displayed on the altitude / range strip.  If the ARRT is switched off or in an invalid mode, it returns 0.  If the instrument is enabled, it returns either `fc.TargetDistance()` or `fc.AltitudeTerrain(false)`.

The rate strip is similar, although it returns different data.

`ARRT_ModePosition()` and `ARRT_PowerPosition()` are really not needed - I could have used `fc.GetPersistentAsNumber("ARRT_On")` and `fc.GetPersistentAsNumber("ARRT_Mode")`, which would have been less expensive.  *(I probably will remove them for that reason)*.

###Collider Actions

```Lua
function ARRT_TogglePower()
	local switchOn = fc.TogglePersistent("ARRT_On")

	if switchOn > 0 then
		arrtOn = true
	else
		arrtOn = false
	end
end
```

The collider actions are Lua scripts that toggle their associated persistent variables, and then set their relevant local booleans based on the new value of those persistents.  This could have been written much more compactly as

```Lua
    arrtOn = (fc.TogglePersistent("ARRT_On") > 0)
```

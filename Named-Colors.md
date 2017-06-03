Avionics Systems Named Colors system is 100% compatible with RasterPropMonitor, meaning that a MAS IVA can use the same color names as an RPM IVA.

Custom colors are declared in config nodes, which may be placed in any .cfg file.  A custom color node looks like this:

```
RPM_GLOBALCOLORSETUP
{
	COLORDEFINITION
	{
		name = MOARdV_IndicatorLampOff
		color = 0, 0, 0, 255
	}
	COLORDEFINITION
	{
		name = MOARdV_IndicatorLampGreen
		color = 0, 255, 58, 255
	}
	...
}
```

Each color must contain a `name` and `color` field, and each name should be unique.  In the case of duplicate names, only the last name's color is stored.  The `color` field defines the red, green, blue, and alpha channel values, each of which range from 0 to 255.

To use a named color, it must be prefixed with `COLOR_` (for example, `COLOR_MOARdV_IndicatorLampOff`).

These global colors that are defined in config files may be overridden in each command pod by adding an `RPM_COLOROVERRIDE` node, as explained in the [[MASFlightComputer]] documentation.
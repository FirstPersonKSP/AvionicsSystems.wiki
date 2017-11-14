This page will show suggested configurations for some of the better-known RasterPropMonitor bridge modules. An RPM bridge module is a module that is included with a mod that allows the mod to display on an RPM MFD.  In RasterPropMonitor, RPM added the bridge module to the part when RPM initialized in the Flight scene.  MAS does not do that, so the prop config author will need to account for that, as shown below.

Note that this page is not comprehensive - there may be mods out there that I don't know about, or mods I have not installed.

Routing button clicks to the bridge modules is a little more complex than it was in RasterPropMonitor, but it is also drastically more flexible and configurable.  In the examples below, I assume each of the soft keys (up, down, left, right, enter, escape, home, next, and previous) set a particular persistent variable when they're clicked, and they clear that persistent variable to -1 when released.  We have to clear the variable to a special value, because repeatedly clicking on the same button otherwise will not register as multiple clicks in the mod.

All of these configurations are intended for the ALCORMFD40x20 prop, configured with a screen size of 512 x 512, and a text font size of 16 x 32.  Note that RasterPropMonitor used a 640 x 640 screen size, but 640 x 640 render texture sizes are inefficient, since they are not a power-of-2 in each dimension.

**Note:** If you run into problems with these configurations, please let me know.  There could be errors, or bugs in MAS that cropped up since they were initially posted.

## DPAI

NavyFish's [Docking Port Alignment Indicator](https://forum.kerbalspaceprogram.com/index.php?/topic/40423-131-docking-port-alignment-indicator-version-670-updated-053117/) provides alignment information for docking vessels in orbit.  It also allows the pilot to change reference parts and select ports on the target vessel during flight.

### Module Manager Patch

### MASMonitor Nodes

## Engine Ignitor

(Not tested / configured - it's not clear if there's a current version of this mod)

### Module Manager Patch

### MASMonitor Nodes


## SCANsat

DMagic's [SCANsat](https://forum.kerbalspaceprogram.com/index.php?/topic/72679-13x-scansat-v181-real-scanning-real-science-at-warp-speed-october-11-2017/) maps worlds, recording altitude, biome, and anomaly information.  When used in conjunction with RPM, it can be used to display a map on an MFD display.

### Module Manager Patch

### MASMonitor Nodes

## VesselView

(Not tested / configured)

### Module Manager Patch

### MASMonitor Nodes


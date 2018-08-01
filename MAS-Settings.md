![MAS Settings dialog](https://imageshack.com/a/img924/980/3S288B.jpg)

Settings are stored in a KSP Scenario block in the persistent save file, so settings are per-save game, not per-installation.

A couple of options that may be of interest to players - MAS adds many radio navigation beacons, and MAS can add those beacons to the stock Custom Waypoint system.  This allows MAS to select those beacons as standard navigation waypoints.  However, it also adds many waypoints to the Kerbin map.  Another, less intrusive, option is to add Kerbin's ground stations to the waypoint system.  This option adds only a few waypoints, including one at KSC, which can be useful when navigating across Kerbin.

The following settings may be configured through the MAS Settings dialog:

## General Settings

These are general-purpose settings that may help performance on lower-spec computers.

### Verbose Logging

This setting controls the amount of information MAS will write to the KSP logs.  Checking this option is recommended for support and diagnostics.  During normal game play, unchecking this option will reduce the amount of information being written, and it may help performance.

### Lua Update Priority

Because Lua script execution can have a large impact on performance and garbage collection, this slider may be adjusted to reduce the number of Lua scripts executed during each FixedUpdate.  A priority of 1 means all scripts are executed each update, while a 2 means 1/2 of the scripts are executed, and so on.  Setting this to a larger number will help lower-spec computers when playing in an IVA, but it may cause some instruments to appear slightly laggy.

### Camera Texture Size

Controls the size of the render texture used to draw the camera views.  For lower-spec computers with less video memory, this may help avoid oversubscribing video memory, which will affect performance.  Note that smaller sizes do not significantly impact actual render times.

### Add CommNet Ground Stations as Custom Waypoints

MAS can add CommNet ground stations to the KSP Custom Waypoints system.  Doing so allows selecting one of these ground stations as a navigation waypoint during flight.

## Radio Navigation

Most of these settings are tied to the [[MASINavigation]] module and [[Radio Navigation]].  They are used to control the propagation of radio navigation signals by modifying the computed distance from a radio beacon to the horizon.

### Add Nav Beacons as Custom Waypoints

When checked, this option will add all radio navigation beacons as custom waypoints.  Doing so allows these beacons to be selected using the stock waypoint system, but it also means many extra waypoints showing up in the tracking station.  Unchecking this option will remove these beacons.  There are over thirty nav beacons, so this option can clutter Kerbin in the Map View.

### Radio Propagation

Radio Propagation is a global multiplier that affects all nav beacon types.  It is used to adjust the distance to the horizon.  Stock Kerbin is so small that the horizon is only a few kilometers from most of these beacons, so this slider can make radio beacons more useful.

### NDB, VOR, and DME Propagation

These sliders are multipliers to the individual radio navigation transmitter categories that are applied in addition to the global Radio Propagation.  For instance if Radio Propagation is set to 200%, and VOR Propagation is set to 150%, then all VOR beacons will have a range of 300% of the actual distance to the horizon (200% x 150%, or 2.0 x 1.5).

### Reset Nav Beacon Waypoints

This is a checkbox that will force all Radio Nav beacons to be re-registered with the stock KSP custom waypoint mechanism.  Normally, the only time you need to check this is if you have added, remove, or changed settings in a mod that resizes the planet (a mod such as Kopernicus) without abandoning the previous game.

## Advanced Option

**WARNING:** This option requires editing your save game's persistent.sfs file.  If you don't know what that is, or where it is, you should *not* be changing it.  Mistakes editing the save file can corrupt it, preventing you from loading that save.  This option is intended only for advanced players who are familiar with editing KSP files.  I will not provide support for anyone who loses their saved game due to a mistake manually editing the persistent file.

If you have configured MAS to your liking, and you want to hide the MAS App Launcher Button, you may edit your persistent file (save file) to instruct MAS to never show the App Launcher button again.  Exit KSP first!  In your persistent file, search for the SCENARIO node named 'MASConfig'.  Change the `HideGui` field from `False` to `True`.  The MAS Settings app launcher can be restored by changing this field back to `False`.  Note that MAS Settings are per-game, so if you have multiple saves where you want to hide the app launcher, you will have to edit multiple files.
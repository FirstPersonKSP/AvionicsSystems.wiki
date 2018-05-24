![MAS Settings dialog](https://imageshack.com/a/img921/7902/BwbEWa.jpg)

Settings are stored in a KSP Scenario block in the persistent save file, so settings are per-save game, not per-installation.

The following settings may be configured through the MAS Settings dialog:

## General Settings

These are general-purpose settings that may help performance on lower-spec computers.

### Verbose Logging

This setting controls the amount of information MAS will write to the KSP logs.  Checking this option is recommended for support and diagnostics.  During normal game play, unchecking this option will reduce the amount of information being written, and it may help performance.

### Lua Update Priority

Because Lua script execution can have a large impact on performance and garbage collection, this slider may be adjusted to reduce the number of Lua scripts executed during each FixedUpdate.  A priority of 1 means all scripts are executed each update, while a 2 means 1/2 of the scripts are executed, and so on.  Setting this to a larger number will help lower-spec computers when playing in an IVA, but it may cause some instruments to appear slightly laggy.

### Camera Texture Size

Controls the size of the render texture used to draw the camera views.  For lower-spec computers with less video memory, this may help avoid oversubscribing video memory, which will affect performance.  Note that smaller sizes do not significantly impact actual render times.

## Radio Navigation

Most of these settings are tied to the [[MASINavigation]] module and [[Radio Navigation]].  They are used to control the propagation of radio navigation signals by modifying the computed distance from a radio beacon to the horizon.

### Add Nav Beacons as Custom Waypoints

When checked, this option will add all radio navigation beacons as custom waypoints.  Doing so allows these beacons to be selected using the stock waypoint system, but it also means many extra waypoints showing up in the tracking station.  Unchecking this option will remove these beacons.

### Radio Propagation

Radio Propagation is a global multiplier that affects all nav beacon types.  It is used to adjust the distance to the horizon.  Stock Kerbin is so small that the horizon is only a few kilometers from most of these beacons, so this slider can make radio beacons more useful.

### NDB, VOR, and DME Propagation

These sliders are multipliers to the individual radio navigation transmitter categories that are applied in addition to the global Radio Propagation.  For instance if Radio Propagation is set to 200%, and VOR Propagation is set to 150%, then all VOR beacons will have a range of 300% of the actual distance to the horizon (200% x 150%, or 2.0 x 1.5).

### Reset Nav Beacon Waypoints

This is a checkbox that will force all Radio Nav beacons to be re-registered with the stock KSP custom waypoint mechanism.  Normally, the only time you need to check this is if you have added, remove, or changed settings in a mod that resizes the planet (a mod such as Kopernicus) without abandoning the previous game.

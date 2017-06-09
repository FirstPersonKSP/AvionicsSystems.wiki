![MAS Settings dialog](http://imageshack.com/a/img923/6104/5oIFFv.jpg)

Settings are stored in a KSP Scenario block in the persistent save file, so settings are per-save game, not per-installation.

The following settings may be configured through the MAS Settings dialog:

### Verbose Logging

This setting controls the amount of information MAS will write to the KSP logs.  Checking this option is recommended for support and diagnostics.  During normal game play, unchecking this option will reduce the amount of information being written, and it may help performance.

### Lua Update Priority

Because Lua script execution can have a large impact on performance and garbage collection, this slider may be adjusted to reduce the number of Lua scripts executed during each FixedUpdate.  A priority of 1 means all scripts are executed each update, while a 2 means 1/2 of the scripts are executed, and so on.  Setting this to a larger number will help lower-spec computers when playing in an IVA, but it may cause some instruments to appear slightly laggy.

### Radio Navigation

These settings are tied to the MASINavigation module.  They are used to control the propagation of radio navigation signals by modifying the computed distance from a radio beacon to the horizon.

**Radio Propagation** is a global multiplier that affects all nav beacon types.  The other three options affect only the specified beacon type.
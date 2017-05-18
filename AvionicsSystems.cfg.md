**NOTE:** The config file is subject to change.  Currently, it requires manual editing.

The config file for AvionicsSystems provides a number of user-tunable parameters, allowing players to adjust MAS to better fit their gameplay preferences.  The config file resides at AvionicsSystems/PluginData/AvionicsSystems.cfg.  The default config values are listed below.

```
AvionicsSystems
{
	VerboseLogging = false
	ElectricCharge = ElectricCharge
	
	Navigation
	{
		GeneralPropagation = 1.0
		NDBPropagation = 1.0
		VORPropagation = 1.2
		DMEPropagation = 1.4
	}
}
```

* **VerboseLogging**: Verbose logging enables MAS to write a large amount of diagnostic and status information to KSP.log.
* **ElectricCharge**: Some mods replace stock `ElectricCharge` with another resource.  Changing this parameter will tell MAS what the new 'power' resource is, so that queries to `fc.CurrentPower()` and related variables return the correct values.
* **Navigation**: Tuning parameters related to the MAS Navigation module are in this node.  `GeneralPropagation` applies to all radio types in addition to their specific propagation scalar.
    * **GeneralPropagation**: An overall scalar applied to radio line-of-sight calculations.  Due to the sharp curvature of stock KSP worlds, LOS shifts very rapidly with height, so the GeneralPropagation field allows changing that.
    * **NDBPropagation**: A scalar that is applied to non-directional beacon (NDB) stations.
    * **VORPropagation**: A scalar that is applied to VHF omnidirectional range (VOR) stations.
    * **DMEPropagation**: A scalar that is applied to distance measuring equipment (DME) stations.

Welcome to the AvionicsSystems wiki!

Right now, this is a skeletal wiki that will eventually hold the documentation for MOARdV's Avionics Systems (MAS), a replacement plugin for RasterPropMonitor.

## Development Builds

See the [[Dev Builds]] page for info on development builds.

## Frequently Asked Questions

The [[FAQ]] will (hopefully) answer common questions.

## Configuring Avionics Systems

-TODO-

## Avionics Systems Variable Documentation

This documentation is work-in-progress, and it may change drastically.  The methods listed on the pages below are implemented and functional *(for some definition of functional)*, but there may be additional methods added as time progresses.  In addition to the documentation below, there's also a mapping of RPM variables to MAS variables in [this document](https://github.com/MOARdV/AvionicsSystems/blob/master/Documents/RPM-VariableList.txt).

* [[MASFlightComputerProxy]] - The interface with the core Flight Computer module.
* [[MASIChatterer]] - The interface with the Chatterer mod.
* [[MASIFAR]] - The interface with the Ferram Aerospace Research mod.
* [[MASIKAC]] - The interface with the Kerbal Alarm Clock mod.
* [[MASIMechJeb]] - The interface with the MechJeb mod.
* [[MASINavigation]] - Interfaces to specialized planetary navigation functions, including radio navigation emulation.
* [[MASIRealChute]] - The interface with the RealChute mod (and methods to control stock parachutes).
* [[MASITransfer]] - The interface to interplanetary transfer calculations such as those found in the Protractor mod.

Until the real documentation shows up, take a peek at some of the example pages:

[[Lua Scripting Example]] - contains a breakdown of a custom Lua script used in MAS development.

[[JSIActionGroupSwitch Example]] - using MASComponent to duplicate JSIActionGroupSwitch, JSILabel, and JSICallbackAnimator.

[[RasterPropMonitor Example]] - using MASMonitor (work in progress).

## Avionics Systems Part Modules

The following modules may be added to parts to enhance the IVA experience, or, in the case of MASRadar, to enhance gameplay experience in general.

* [[MASCamera]] - This part module allows MFDs to show external camera views.  It is similar to JSIExternalCameraSelector, but it has some key differences.
* [[MASFlightComputer]] - This part module is *required* on all pods that will use MAS-enabled IVAs.
* [[MASRadar]] - This part module provides a simple automatic target selection feature.  It has context menu controls, allowing it to be used without being in IVA.
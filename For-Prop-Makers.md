**NOTE:** This page is work-in-progress.  Currently, it contains the information that was on the Home page

For a first look at a MAS config file, with an explanation of the what's and why's, look at [[Tutorial 1 Throttle]].  For an interactive prop, look at [[Tutorial 2 Action Group Button]].  A more involved example is [[Tutorial 3 RPM Modules]], which shows suggested values for using external modules designed to interact with RasterPropMonitor.  [[Tutorial 4 JSIActionGroupSwitch]] shows how to use MASComponent to duplicate JSIActionGroupSwitch, JSILabel, and JSICallbackAnimator.  Another description of converting a prop to MAS is available on the [KSP Forum](https://forum.kerbalspaceprogram.com/index.php?/topic/173879-wip-real-ivas-for-bdb/&tab=comments#comment-3356741).  It's primarily geared towards converting an ASET toggle switch to MAS.

A key feature in MAS is the [MAS Action Group](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputer#mas_action_group) (MAS AG).  The MAS AG allows an IVA maker to create a highly customized gameplay experience for a particular IVA when used with a mod's parts.  For instance, the [MAS Apollo IVA](https://github.com/MOARdV/MOARdVPlus) is designed specifically for use with the Bluedog Design Bureau's Apollo/Saturn (Kane/Sarnus) parts.  The IVA has bespoke switches that connect to specific parts in the mod, giving the player a much more detailed immersive gameplay environment.  The MAS AG allows the IVA and prop creator to design an IVA around a specific set of parts, and tie control of those parts to specific switches, without requiring the player to configure his or her vessel correctly.

Some general discussion for prop makers can be found in the notes for [[Porting from RPM]].  There are some examples listed below, but perusing the props in MOARdV/MAS_ASET and MOARdV/Props will give you concrete examples.  [[Tips and Tricks]] provides some guidelines on how to take advantage of MAS.  There are a few [[Keyword]] values that may be useful when configuring props.  Familiarity with [[Persistent Variables]] is a must for immersive IVA development.  The [[Formatted Rich Text]] used in MAS is very similar to that used in RasterPropMonitor.

[[Named Colors]] allow for a consistent look-and-feel in a set of props, and they allow the IVA creator to change those colors by editing only one file, instead of hundreds of prop configurations.  In addition, all of the colors from the [XKCD color table](https://xkcd.com/color/rgb/), as well as some KSP custom colors are available through the Named Color system.

[[Lua Scripting]] is a key enhancement for Avionics Systems.  Basic MAS has a lot of capability, but you can do much, much more with a little bit of scripting.

Make sure to look at the paragraph in the preceding section about MAS Action Groups.  While a general-purpose IVA can be a lot of fun, designing an IVA and controls specific to a particular set of parts can make for compelling gameplay.

If you're suffering from insomnia, you can always peruse a lengthy look [[Under the Hood]].

### Prop Generation Tool

The [[Prop Config]] tool is a Windows executable written in C#.  It is designed to automate most of the copy/paste/edit tedium of generating MAS-compatible prop configurations for the ASET prop packs.

### Avionics Systems Prop Modules

MAS uses two prop modules to provide functionality in IVA, and one to extend stock behavior.  The first two modules can contain multiple components.  The modules are:

* [[MASComponent]] - The general-purpose prop module.  It can be used for handling colliders, animating props, providing labels, and so forth.
* [[MASMonitor]] - The prop module for MFDs and other "monitor" style displays.
* [[MASNavBall]] - A drop-in enhancement for the stock InternalNavBall module that allows the navball to be switched off, and provides an option to limit the max navball spin rate to simulate mechanical limitations.

### Avionics Systems Function Documentation

This documentation is automatically generated from the source code.  In addition to the detailed listing below, there is the [[Index of Functions]] that lists all functions / methods / variables available in MAS in a single, alphabetized index (surpassing 900 functions in January 2019). Generally, I update the wiki documentation at about the same time that I release an update.  In addition to the documentation below, there's also a mapping of RPM variables to MAS variables in [this document](https://github.com/MOARdV/AvionicsSystems/blob/master/Documents/RPM-VariableList.txt).

* [[MASFlightComputerProxy]], [[MASFlightComputerProxy2]], and [[MASFlightComputerProxy3]] - `fc` - The interface with the core Flight Computer module.  The module is split across three pages, grouped by category.
* [[MASIChatterer]] - `chatterer` - The interface with the Chatterer mod.
* [[MASIEngine]] - `engine` - The interface with aircraft-oriented engine features (thrust reverser) and the Advanced Jet Engine mod.
* [[MASIFAR]] - `far` - The interface with the Ferram Aerospace Research mod.
* [[MASIKAC]] - `kac` - The interface with the Kerbal Alarm Clock mod.
* [[MASIMechJeb]] - `mechjeb` - The interface with the MechJeb mod.
* [[MASINavigation]] - `nav` - Interfaces to planetary navigation functions, including [[Radio Navigation]] emulation and Waypoint selection.
* [[MASIRealChute]] - `parachute` - The interface with the RealChute mod and methods to control stock parachutes.
* [[MASITransfer]] - `transfer` - The interface to interplanetary transfer calculations such as those found in the Protractor mod and the MAS Maneuver Planner, which allows for basic orbital maneuvers.
* [[MASIVTOL]] - `vtol` - The interface with the WBI VTOL Manager mod.

### Fonts

Available fonts (for use on [[MASMonitor]] displays, and for [[MASComponent]] TEXT) are detailed on the [[Fonts]] page.

### Shaders

[[MASCamera]] cameras may apply a post-processing shader to the camera output it creates.  The available shaders and the tunable properties of those shaders are described on the [[Shaders]] page.

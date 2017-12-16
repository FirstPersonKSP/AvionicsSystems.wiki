## MOARdV's Avionics Systems Quick Start Guide

### Installation

1) Delete any existing GameData/MOARdV/AvionicsSystems directory.  I recommend this
approach over copying over an existing installation because sometimes I move
files around, and having multiple copies could have side-effects that look like bugs.

2) Unzip the GameData directory in the zip file into your GameData directory.
The only directory in this zip file's GameData directory is the MOARdV
directory, so telling it to overwrite the existing folder is safe (refer to step
1 above).

3) Download and install the current version of Module Manager from [the forum](http://forum.kerbalspaceprogram.com/index.php?/topic/50533-112-module-manager-2625-may-19th-where-the-singularity-started/) if you do not already have it.

4) If you have any questions, read the [[FAQ]].  If your question is not answered, ask me on [the forum](http://forum.kerbalspaceprogram.com/index.php?/topic/160856-wip-130-moardvs-avionics-systems-mas-interactive-iva-v020-29-may-2017/).

Avionics Systems does not require MM to function, but most IVA creators use MM to replace
a stock IVA with a MAS-enabled version (including the example IVA included in
this distribution).  There is a good chance you've installed
MM already, so make sure you have the current version.  It is *not* included in
the MAS distribution.

If you have installed correctly, the directory structure should look like this:

```
GameData +
	 + MOARdV +
	          + AvionicsSystems
		  + FlightSystems
		  + MAS_ASET
		  + MFD
		  + Props
		  + Scripts
		  + Sounds
```

The contents of each directory are:

* MOARdV/AvionicsSystems: The MAS plugin, the MoonSharp Lua interpreter, and other
 required files.  If you delete this directory, the mod will not work.
* MOARdV/FlightSystems: Config files for MAS-enabled IVAs, and MM configs to supplement
the IVAs.  A text file is included for each IVA that provides supplemental information about that IVA.
* MOARdV/MAS_ASET: MAS-enabled props using alexustas's [ASET Props](https://forum.kerbalspaceprogram.com/index.php?/topic/116430-aset-props-pack-v15-for-the-modders-who-create-iva/) pack.  These
 DO NOT replace RPM props.  They are the props I use for developing and testing MAS.
 If you are not using one of my MAS-enabled IVAs, you do not have to keep this directory.
* MOARdV/MFD: Page definitions, text, and textures for MFDs.
* MOARdV/Props: Props developed by alexustas that are not part of his official
 props packs that may be used in my MAS-enabled IVAs.  Like the MAS_ASET directory,
 you do not need to keep this directory if you're not using one of my IVAs.
* MOARdV/Scripts: Lua scripts used by the props in MOARdV/Props.  You can use
 these for reference writing your own scripts, or you can delete them if you're deleting
 the Props directory.
* MOARdV/Sounds: Sound files bundled as part of the MAS installation.

### Playing

Start KSP.  In the VAB (or the SPH, if you're one of those spaceplane players :-) ), grab the Yarbrough command pod and put its heat shield beneath it.  Build the rest of a spaceship.

Some things to note: cameras in MAS behave a little differently than they did in RPM.  Most importantly, you *must* name each camera.  To do this: in the editor, right-click the camera.  There is a button to change its name.  Click that, and type in a name.  Each name should be unique, and you should probably give it a useful name.  However, if there is a camera on a docking port module, it should already have the name "DockCam".  Do not change this name - this is how the MFD is able to select the docking port view during docking operations.

The SDHI Para-docks (both the Clamp-o-Tron and IACBM) have docking cameras and radars, as does the stock Clamp-o-Tron (1.25m variant).  The ALCOR external camera part has a camera installed on it, as well.  Remember to name each ALCOR camera in the VAB.

Once you're done building, launch the ship.  When everything settles down, switch to IVA view.  You'll be in the left seat, with three MFDs, a fancy FDAI NavBall, and lots of buttons in front of you.  On the left panel, below the side window, are the light switches and dimmer knobs.  Adjust the instrument panel and cabin lights until you're happy.

Start pushing buttons!  (or, read the [[Yarbrough Quickstart]] for better instructions)
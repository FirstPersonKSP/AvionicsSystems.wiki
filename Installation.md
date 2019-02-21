## MOARdV's Avionics Systems Quick Start Guide

### Installation

1) Delete any existing GameData/MOARdV/AvionicsSystems directory.  I recommend this approach over copying over an existing installation because sometimes I move files around, and having multiple copies could have side-effects that look like bugs.

2) Unzip the GameData directory in the zip file into your GameData directory. The only directory in this zip file's GameData directory is the MOARdV directory, so telling it to overwrite the existing folder is safe (refer to step 1 above).

3) Download and install the current version of Module Manager from [the forum](http://forum.kerbalspaceprogram.com/index.php?/topic/50533-112-module-manager-2625-may-19th-where-the-singularity-started/) if you do not already have it.

4) Download and install both [ASET Props](https://forum.kerbalspaceprogram.com/index.php?/topic/116430-aset-props-pack-v15-for-the-modders-who-create-iva/) and [ASET Avionics](http://forum.kerbalspaceprogram.com/index.php?/topic/116479-aset-avionics-pack-v-20-for-the-modders-who-create-iva/).

5) If you have any questions, read the [[FAQ]].  If your question is not answered, ask me on [the forum](http://forum.kerbalspaceprogram.com/index.php?/topic/160856-wip-130-moardvs-avionics-systems-mas-interactive-iva-v020-29-may-2017/).

Avionics Systems does not require MM to function, but most IVA creators use MM to replace a stock IVA with a MAS-enabled version (including the example IVAs included in this distribution).  There is a good chance you've installed MM already, so make sure you have the current version.  It is *not* included in the MAS distribution.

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

* MOARdV/AvionicsSystems: The MAS plugin, the MoonSharp Lua interpreter, and other required files.  If you delete this directory, the mod will not work.
* MOARdV/FlightSystems: Config files for MAS-enabled example IVAs, and MM configs to supplement the IVAs.  A text file is included for each IVA that provides supplemental information about that IVA.
* MOARdV/MAS_ASET: MAS-enabled props using alexustas's [ASET Props](https://forum.kerbalspaceprogram.com/index.php?/topic/116430-aset-props-pack-v15-for-the-modders-who-create-iva/) and [ASET Avionics](http://forum.kerbalspaceprogram.com/index.php?/topic/116479-aset-avionics-pack-v-20-for-the-modders-who-create-iva/) packs.  These props DO NOT replace RPM props.
* MOARdV/MFD: Page definitions, text, and textures for MFDs.
* MOARdV/Props: Props developed by alexustas that are not part of his official props packs.
* MOARdV/Scripts: Lua scripts used by the props in MOARdV/Props.  You can use these for reference writing your own scripts.
* MOARdV/Sounds: Sound files bundled as part of the MAS installation.

### Playing

Start KSP.  In the VAB, grab the stock Mk1 command pod. Build the rest of a spaceship.

Once you're done building, launch the ship.  When everything settles down, switch to IVA view.  You'll be in the pilot's seat, with some buttons and instruments.  Look at the [[Operations Manual Mk1]] for a tour of the IVA and some tips for flying a basic suborbital flight.

Some things to note for later builds:

Cameras in MAS behave a little differently than they did in RPM.  Most importantly, you should name each camera or docking port camera.  To do this: in the editor, right-click the part.  There is a button to change its name.  Click that, and type in a name.  Each name should be unique, and you should probably give it a useful name, since that name can be displayed on MFDs.

The SDHI Para-docks and stock Clamp-o-Tron docks have MM patches to add MAS cameras.  The ALCOR external camera part included in the ALCOR advanced lander has a camera installed on it, as well.

Some of the more advanced instruments have user guides in the companion mod [MOARdVPlus](https://github.com/MOARdV/MOARdVPlus/wiki).
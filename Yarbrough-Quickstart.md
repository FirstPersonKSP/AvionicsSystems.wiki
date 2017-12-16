## Introduction

*IN PROGRESS*

The [Yarbrough08 Mk.1-1A2](https://forum.kerbalspaceprogram.com/index.php?/topic/88604-wip-105-2-kerbal-command-pod-mk-1-1-a2-alpha-04-spacedock/) is the primary development command pod for Avionics Systems.  It is a 2 Kerbal pod suitable for a variety of missions.  AS a MAS-enabled pod, it is primarily focused on Kerbin orbital missions, although future updates will make it suitable for Mun and Minmus flights as well.

The pod has not been updated since KSP 1.0.5, and it is marked as an alpha, but (with the application of a Module Manager patch included in MAS) it is perfectly suitable for use in KSP 1.3.1.

This page will walk you through basic tasks with the MAS-enabled command pod.  It assumes you have installed MechJeb, and that MechJeb is available on this craft.  It further assumes RealChute is installed, and a RealChute parachute is installed for landing.  If you don't have those mods installed, you will have to modify some steps below.

*CAUTION:* MAS and the Yarbrough command pod IVA are still under development.  If I have not updated this page, what you see may not match these images.

## In the VAB

The command pod is named "Mk1-1 A2 Command Pod [A0.4]".  Place it and its heat shield "Mk1-1 A2 CP HeatShield [A0.4]".  Note that the heat shield includes RCS thrusters good for roll, lateral translation, and forward thrust.  The service module will need RCS thrusters pointed aft to provide full translation capability.

*camera naming picture*

Provided you have installed the ASET external camera, you should give it a name.  All MAS cameras should be named, with the exception of docking port cameras.  Docking port cameras should already be named "DockCam", which must be used if the camera is to show up in the docking port view.

Once you've got a suitable spacecraft assembled, launch it.

## Pre-flight Tasks

Once you enter the IVA view, you may notice it is dark.  Interior lights are not enabled by default.

*1st interior - dark*

Look to the left, and you will see the lighting control panel.  The "INST. PANEL" knob controls instrument panel lighting, and the "LEFT CABIN" knob controls the cabin lights for the left seat.  The "CABIN FLIGHT" button toggles a less bright ambient light for the entire cabin.  The knobs may be adjusted by clicking and holding.  The "EXT LIGHT" controls the Lights action group.

*cabin lights panel*

One thing to note about the many, many buttons in the IVA: If they have a border with a caption, such as "CABIN FLIGHT", they are clickable.  If they have a border, but no caption, such as the button on the COMM NET panel with the glowing green "VOICE" caption, they are information displays.  Some control panels have many buttons packed together, such as the SAS panel, that do not have borders.  These are also clickable buttons.

Adjust the lighting to your taste, and then look back forward.

*forward view, lights on, preflight*

There is (currently) one MFD1 and two MFD2 panels for this crew station.  The MFD1 is intended to behave like a primitive MFD.  It is also due to be relocated to allow a third MFD2 to be placed here.

The FDAI (Flight Director / Attitude Indicator) has been switched ON (note the power toggle below the FDAI GUID MODE panel), and set to indicate surface prograde (the knob points at SURFACE, and the + / - toggle switch is set to +.  Several of the panels have separate power switches (the CLOCK, X-POINTER, AR/RT, MECHJEB, and GLOBUS/IMP, for instance).

The remaining pre-flight tasks are primarily conducted on the MFD2 panels.
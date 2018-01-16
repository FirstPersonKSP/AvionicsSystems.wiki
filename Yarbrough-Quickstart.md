## Introduction

The [Yarbrough08 Mk.1-1A2](https://forum.kerbalspaceprogram.com/index.php?/topic/88604-wip-105-2-kerbal-command-pod-mk-1-1-a2-alpha-04-spacedock/) was the primary development command pod for Avionics Systems through most of 2017.  It is a 2 Kerbal pod suitable for a variety of missions.  AS a MAS-enabled pod, it is primarily focused on Kerbin orbital missions, although future updates will make it suitable for Mun and Minmus flights as well.

The pod has not been updated since KSP 1.0.5, and it is marked as an alpha, but (with the application of a Module Manager patch included in MAS) it is perfectly suitable for use in KSP 1.3.1.

This page will walk you through basic tasks with the MAS-enabled command pod.  It assumes you have installed MechJeb, and that MechJeb is available on this craft.  It further assumes RealChute is installed, and a RealChute parachute is installed for landing.  If you don't have those mods installed, you will have to modify some steps below.

*CAUTION:* MAS and the Yarbrough command pod IVA are still under development.  If I have not updated this page, what you see may not match these images.  Some of the MFD pages you access that aren't listed here may be placeholders.

## In the VAB

The command pod is named "Mk1-1 A2 Command Pod [A0.4]".  Place it and its heat shield "Mk1-1 A2 CP HeatShield [A0.4]".  Note that the heat shield includes RCS thrusters good for roll, lateral translation, and forward thrust.  The service module will need RCS thrusters pointed aft to provide full translation capability.

![](http://imageshack.com/a/img924/6523/qKxB67.jpg)

Provided you have installed the ASET external camera, you should give it a name.  All MAS cameras should be named, with the exception of docking port cameras.  Docking port cameras should already be named "DockCam", which must be used if the camera is to show up in the docking port view.

Once you've got a suitable spacecraft assembled, launch it.

## Pre-flight Tasks

Once you enter the IVA view, you may notice it is dark.  Interior lights are not enabled by default.  Don't worry about the MFDs yet - let's turn on the lights.

![](http://imageshack.com/a/img923/2834/JkJJea.jpg)

Look to the left, and you will see the lighting control panel.  The "INST. PANEL" knob controls instrument panel lighting, and the "LEFT CABIN" knob controls the cabin lights for the left seat.  Both knobs are dimmer switches - the instrument backlight and the two cabin lamps can be adjusted to a desired brightness (the right cabin lamp is controlled by the Kerbin in the the right-hand seat).  The "CABIN FLIGHT" button toggles a less bright ambient light for the entire cabin.  The "EXT LIGHT" controls the Lights action group.  The dimmer switches may be adjusted by clicking on the sides of the control, or by clicking and holding.

![](http://imageshack.com/a/img922/3536/aGFfMN.jpg)

One thing to note about the many, many buttons in the IVA: If they have a border with a caption, such as "CABIN FLIGHT", they are clickable.  If they have a border, but no caption, such as the button on the COMM NET panel with the glowing green "VOICE" caption, they are information displays.  Some control panels have many buttons packed together, such as the SAS panel, that do not have borders.  These are also clickable buttons.

Adjust the lighting to your taste, and then look back forward.

![](https://imageshack.com/i/pmHU6bYnj)

There are (currently) one MFD1 and two MFD2 panels for this crew station.  The MFD1 is intended to behave like an older MFD.  It is also due to be relocated to allow a third MFD2 to be placed here as part of the IVA modernization.

The Apollo-style FDAI (Flight Director / Attitude Indicator) has been switched ON (note the power toggle below the FDAI GUID MODE panel), and set to indicate surface prograde (the knob points at SURFACE, and the + / - toggle switch is set to +.  Several panels have separate power switches like the FDAI (such as the CLOCK, X-POINTER, and AR/RT).

The remaining pre-flight tasks will be conducted on the MFD2 panels.  On one of the MFD2 panels, click on the button next to the caption "LAUNCH".

![](https://imageshack.com/i/pofxuJ5cj)

Green-bordered captions on the upper and lower edges of an MFD page indicate page selector buttons.  If a caption has a bluish-gray or cream color, it indicates an action for the current page.  From the STANDBY page ("STBY") or the ORBIT page ("ORBIT"), all softkeys lead to other pages.  The STANDBY page is the default page for an MFD.  The ORBIT page is a good choice for a default page while in flight.

After pressing "LAUNCH" on the STANDBY page, you are directed to the PRE-LAUNCH page.  This page is used to set up launch parameters in MechJeb - specifically, the targeted launch altitude and the inclination.  If you do not have MechJeb installed, this page will not be terribly useful.

The buttons along the bottom row are used to select how large of a change each press of the up or down keys will cause, with CLEAR used to reset the value to zero.  To switch between the launch altitude and inclination, press either "ALT" or "INC" on the top of the page.  To change the selected value, press the up or down arrow buttons in the button cluster on the lower-right of the MFD.

If you are tracking a target, its orbit will display on the map, allowing you to judge when to launch. *A future update will include timers so that you don't have to eyeball the launch timing*.  You can select targets from the TARGET page (accessible from STANDBY or ORBIT).

Once you're happy with the launch parameters, pressing LAUNCH will move you to the LAUNCH page.

## Launch

![](http://imageshack.com/a/img923/2348/FrTexZ.jpg)

The LAUNCH page, as you probably guessed, provides critical information during the ascent phase.  The NavBall's error needles (on the bottom and right sides of the ball) are locked to indicate prograde for whichever mode the SAS Speed Mode is set for - in this view, the "SRF" at the bottom indicates the ship is in surface mode.  The "MODE" button below it allows you to change modes as needed.  For the sake of this launch, the center MFD is set to ORBIT.

When you're ready to launch, press the "AUTO" softkey to enable the MechJeb ascent autopilot, then flip the STAGE switch, located left of the FDAI, above MFD1.

![](http://imageshack.com/a/img924/8674/yug5YZ.jpg)

As the launch progresses, you'll see the displays continuously update.  The ORBIT page will display your orbit's track as it develops, and the LAUNCH page will warn you as fuel runs low.

![](http://imageshack.com/a/img924/5475/fEN9fx.jpg)

If MechJeb is configured to circularize the orbit after launch, you will see the post-maneuver orbit track display on the ORBIT page.  Also note that the MET display in the lower left corner now switches between MET and MNVR, indicating the time until the scheduled maneuver node.  If Kerbal Alarm Clock is installed, the display will also switch to KAC to indicate the next alarm that affects the vessel.

## Orbit

![](http://imageshack.com/a/img923/17/05sYEU.jpg)

Once MechJeb has run its course, the SAS / ATT CTRL panel to the right of the FDAI GUID MODE panel can be used to switch on SAS and set it to a desired mode.  Next to the SAS panel is the POWER panel, which can be used to activate fuel cells and deploy solar panels.

![](http://imageshack.com/a/img922/2811/FzeM9M.jpg)

The "RSRC" button (reachable from STANDBY or ORBIT) displays available resources.  The left column lists fuel remaining on the current stage (in percent, and in kilograms), monopropellant, and power.  The right column has three user-configurable gauges.  The Up/Down arrows will switch between gauges, and the Left/Right arrows will change the displayed resource.  Note that the displayed resource may change when staging if some of the resources are no longer available.

![](http://imageshack.com/a/img922/6935/1WOuYd.jpg)

When you're ready to return to Kerbin, select the "PLAN" softkey from the ORBIT page.  This will bring up the MechJeb Maneuver Planning page.  Currently, this page allows you to change apoapsis or periapsis, or to circularize at a given altitude.  It also allows you to schedule a Hohmann transfer to a target, or to match velocities with the target at closest approach.  The "MODE" button selects which mode the planner is in.  "CREATE" creates the node, "CANCEL" clear the node.  "AUTO" toggles the autopilot, and the Up/Down arrows adjust altitude.

## Landing

![](http://imageshack.com/a/img922/1551/fV2kSm.jpg)

Once the reentry maneuver is scheduled, select the LANDING page by pressing "LAND" from the ORBIT page.  This page provides information useful for landing on Kerbin.  Parachutes may be controlled using the bottom row - "ARM" to arm RealChute parachutes, "DEPLOY" to deploy parachutes manually.  When the "DEPLOY" border is red, it is dangerous to deploy parachutes.  "GEAR" deploys landing gear.

Note that, unlike other map displays, this display centers itself on the prime meridian until a point-of-impact is detected.  At that point, the map centers on the landing site instead of the ship.

![](http://imageshack.com/a/img924/5407/nD0cYV.jpg)

During the final stages of landing, the AR/RT instrument displays radar altimeter data and descent rate.  Just remember to switch it on!

## Recovery

![](http://imageshack.com/a/img922/9517/bF35Rz.jpg)

Once the vessel has successfully landed, the cover on the "RECOVER VESSEL" button flips open, allowing you to recover the vessel and end the flight.

There are many other features not described here - the CLOCK panel includes thumb wheels that can be used to schedule a Kerbal Alarm Clock manual alarm, and it includes a stopwatch timer.  The Globus/IMP instrument can show the vessel's current location (similar to the ORBIT page on the MFD).  The X-Pointer, FDAI, and AR/RT instruments can be used for docking without external cameras.  There are a few MFD pages this quickstart did not visit, and there is the entire collection of MFD1 pages.
## Current Release

### MAS v0.95.1 and v0.95.2
For KSP 1.6.0-1.6.1, 24 February 2019.

*NOTE:* v0.95.2 is a hotfix containing a fix to `fc.FormatString()`.  The two releases are otherwise identical.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.  This is a Scatterer issue.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### For Players
* The Mk1 Command Pod [Operations Manual](https://github.com/MOARdV/AvionicsSystems/wiki/Operations-Manual-Mk1) is now available.

#### ATTENTION IVA MAKERS
* The MAS_IndADV_2Scales props have been removed to make way for modernized versions of the props (some have been added).
* The MASContextMenu part module is deprecated.  It will be removed in v0.96.0.
* `fc.TogglePersistent(persistentName)` no longer returns a string in the corner case where `persistentName` was a string that could not be converted to a number.  In those cases, the persistent is treated like it was 0, and it allows for more efficient evaluation of `TogglePersistent` (it always returns 0 or 1).

#### Fixes
* `fc.FormatString()` now may use the MAS custom formatter options.

#### New Features
* The [ANIMATION_PLAYER](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent#animation_player) now supports looped animations and variable animation speeds.
* `fc.ColorTag(colorName)` returns the [Color Tag](https://github.com/MOARdV/AvionicsSystems/wiki/Formatted-Rich-Text#color-tags-rrggbbaa) that corresponds to the selected named color.  Issue #251.
* Similarly, `fc.ColorComponent(colorName, channel)` will return the R, G, B, or A value for the named color identified by `colorName`.  Issue #251.

#### Miscellaneous
* MiniAVC is no longer packaged with MAS.  I recommend using KSP-AVC for tracking update availability.
* The Wiki pages have been reorganized, and some of the older pages removed.  IVA creator and Prop creator pages have been started, although they haven't been updated completely.

## Under Development

### MAS v0.95.3
For KSP 1.6.0-1.6.1, unreleased.

#### Known Issues
* [CAMERA](https://github.com/MOARdV/AvionicsSystems/wiki/MASMonitor#camera) nodes display artifacts when the Scatterer mod is installed.  This is a Scatterer issue.
* Docking / undocking occasionally causes the MAS system to become unresponsive.  Changing scenes or switching to an unloaded vessel will reset it.
* KSP resets the reference transform when switching seats in IVA.  Issue #243.

#### ATTENTION IVA MAKERS

#### Fixes
* Initialization errors related to IL code generation for certain function signatures has been fixed.  Issue #253.

#### New Features
* `fc.SetPodColorChanger(newState)` and `fc.TogglePodColorChanger()` allow control over a ModuleColorChanger installed on the current IVA's part.  This module typically controls external window glow effects.  `fc.GetPodColorChanger()` returns the current state of the module (on or off), `fc.PodColorChangerExists()` returns 1 if there is a color changer available.
* `fc.SetColorChanger(newState)`, `fc.ToggleColorChanger()`, and `fc.GetColorChanger()` behave similarly to the pod-specific functions, but they apply to all color changer modules.  See also the Color Changer category in [MASFlightComputerProxy](https://github.com/MOARdV/AvionicsSystems/wiki/MASFlightComputerProxy) for further details.
* `fc.MASLandingLatitude()`, `fc.MASLandingLongitude()`, `fc.MASLandingAltitude()`, and `fc.MASLandingTime()` return landing predictions generated using only the MAS landing computer, instead of using installed mods when available.  Issue #255.
* `fc.StockDeltaV()` and `fc.StockDeltaVStage()` report the total vessel delta-V and current stage delta-V as computed by the stock KSP delta-V calculator.  Issue #254.

## Earlier Releases

* [Releases for KSP 1.6.x](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.6.x)
* [Releases for KSP 1.5.x and earlier](https://github.com/MOARdV/AvionicsSystems/wiki/Changelog-KSP-1.5.x-and-older)

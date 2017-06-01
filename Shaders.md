The [[MASMonitor]] CAMERA node can use post-processing shaders to apply various effects to camera views prior to displaying them on the monitor.  All shaders support config-controlled properties that may change in-flight.  For instance, the basic monochrome shader could have the color channels tied to a variable that switched them between grayscale (1, 1, 1) and night vision (0, 1, 0).

The shader is selected in the CAMERA config node using the `shader` field.  The properties are set using the `property` field in the config file.  A property consists of a name and value, separated by a colon (eg, `_Gain:1.2`).  The value may be any valid variable (eg, `_ChannelR:fc.GetThrottle()` ties the red channel to the current throttle setting).  If multiple properties need to be set, each name/value pair should be listed in the same `property` field separated by a semi-colon thus `_Gain:1.2;_ChannelR:fc.GetThrottle()`.

The following shaders are available.

## Basic Monochrome

Converts the image to a monochrome image (black & white or grayscale).  Properties allow adjustments to the gain (to brighten or darken the image), opacity (for use on a HUD), and the color channels (to make it a monochrome green image, for instance, to simulate night vision or other low-light technologies).

**Shader:** `MOARdV/Monochrome`

**Properties:** with defaults listed in parentheses.
* `_Gain`: (1.0) Brightens / darkens the overall image.
* `_ChannelR`: (1.0) Sets the red channel of the displayed image.
* `_ChannelG`: (1.0) Sets the green channel of the displayed image.
* `_ChannelB`: (1.0) Sets the blue channel of the displayed image.
* `_Opacity`: (1.0) Sets the alpha channel of the displayed image.

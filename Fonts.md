For rendering text on [[MASMonitor]] props and in TEXT nodes of [[MASComponent]] props, MAS can use any system font installed on the player's computer, thanks to Unity.  The Unity documentation guarantees Arial is available on all platforms.  Using other common system fonts may or may not work across platforms.

In addition, the following fonts are packaged in the MAS asset bundle.  The names below are the exact names required to select the given fonts (they are also the names of the TTF files the fonts are derived from):

* `digital-7` and `digital-7 (italic)` - 7-segment LED styled typefaces with proportional widths ([see](http://www.dafont.com/digital-7.font)).
* `digital-7 (mono)` and `digital-7 (mono italic)` - same fonts with fixed advance, better for LED/LCD displays.
* `InconsolataGo-Regular` and `InconsolataGo-Bold` - a fixed-width font intended to be easier to read on-screen ([see](http://levien.com/type/myfonts/inconsolata.html)).
* `repet___` (that's 3 underscores) - the Repetition Scrolling font emulates a dot-matrix LCD display ([see](http://www.1001fonts.com/repetition-scrolling-font.html?text=198.36%20m&size=66&fg=ffffff&bg=000000)).
* `LiberationSans-Regular`, `LiberationSans-Bold`, `LiberationSans-Italic`, and `LiberationSans-BoldItalic` - the Liberation Sans serif font, which is a font that typographically fits the footprint of the Arial font found on Windows.  When a requested system is not found, MAS will fall back to using the Liberation Sans regular ([see](https://pagure.io/liberation-fonts)).

**NOTE:** A future MAS update may change the font naming system, so that instead of using a file name, the config will use the font's name (eg, instead of 'LiberationSans-Regular', it would be 'Liberation Sans').

In addition, legacy RasterPropMonitor bitmap fonts may be added to the MAS font system using the following import config node:

```
MAS_BITMAP_FONT
{
	name = JSI_baseFont

	texture = JSI/RasterPropMonitor/Library/Fonts/baseFont
	fontDefinition = JSI/RasterPropMonitor/Library/Fonts/fontDefinition.txt
	fontSize = 16,32
}
```
* **name** - Required.  The name that will be used to access this font is MAS.
* **texture** - Required.  The path to the bitmap that will be imported.
* **fontDefinition** - Required.  The path to the RPM [font definition file](https://github.com/Mihara/RasterPropMonitor/wiki/Making-a-prop-for-RasterPropMonitor#creating-a-bitmap-font).
* **fontSize** - Required.  The size of font glyphs in the texture.  Note that you do not have to use the same size when rendering, although the image quality may suffer if a different size is used.

At the present, MAS does not support the use of TextMeshPro fonts for rendering.
For an example (not finalized) of setting up a MASMonitor module (replacement for RasterPropMonitor):

```
PROP
{
	name = MOARdV.AS-Monitor

	MODEL
	{
		model = JSI/RasterPropMonitor/Library/Components/MFD40x20v2/model
	}
	
	MODULE
	{
		name = MASMonitor
		
		screenTransform = FlatMon40x10Screen // Transform for the monitor
		layer = _Emissive              // What layer to draw on
		screenSize = 512, 512          // Pixel dimensions (w, h)
		fontSize = 16, 32              // Fixed font dimensions
		font = InconsolataGo-Bold      // Default font
		textColor = 255, 255, 255, 255 // Default color of text
		backgroundColor = 0, 0, 16, 255 // Background color
		
		page = MASM-hello
		page = MASM-something else
		...
	}
}
```
Configure a monitor - using the sample prop from RasterPropMonitor in this case.  Many of the options should be familiar if you've set up a RasterPropMonitor prop.  A couple of key differences:

* The font is not a link to a texture.  It is the name of a font.  You can use any font embedded in the MAS Asset Bundle, or a system font, or an imported bitmap font (described later on this page).
* Pages are not defined in the monitor config.  Names of pages are listed here, with the first one being the default page for startup.  Page definitions are separate, and multiple monitors could possibly share the same pages.

A page definition looks like
```
MAS_PAGE
{
	name = MASM-hello
	
	TEXT
	{
		text = Hello, world$$$12345678901234567890123456789012
		font = digital-7 (mono)
		fontSize = 16, 32
		textColor = 0, 255, 0, 255
		variable = fc.GetRCS()
		position = 0,5
	}
	TEXT
	{
		text = InconsolataGo-Bold Monitor Text$$$RCS = [#00ffff]<=0=> $&$ fc.GetRCS()
		position = 0,3
	}	
	TEXT
	{
		text = ABCDEFGHIJKLMNOPQRSTUVWXYZ$$$abcdefghijklmnopqrstuvwxyz
		font = JSI_baseFont
	}
}
```

While not shown in this example, a TEXT node can have `textFile = URL` instead of `text`, and MAS will load the text from that file, similar to what RPM does.  But there are many key differences here:

Each TEXT node can be configured independently.

The first TEXT block shows most of the config options - including `variable`, which allows a variable to control whether that block of text renders at all (in this case, the text is visible only if RCS is on).  The example also shows overriding the default font and default color, along with moving the text to a different position than the top left corner.

The second TEXT block uses the default font and color (defined in the MASMonitor that is using the page), and it includes an override color and a variable.

The last TEXT block uses an imported bitmap font (see below), allowing for text that looks like an RPM display.

One plus to this design is that common parts of an MFD page can be shared - for instance, the top and bottom menus on most MFDs could be saved as a text file that is used by a TEXT block on each page.  To highlight which menu option is active, a separate text block with a different font and/or font color could be used to draw text over the menu layer (all items in a page are on different depths).

Much like the TEXT block, other parts of a page will be modular, with arbitrary screen placement and size for each component (so you could have a small PFD navball in the corner of a page, or multiple external cameras visible at once).

RasterPropMonitor plugins will be supportable - details are still TBD, but I intend to allow BACKGROUND_HANDLER to work, with the additional option of size and placement being configurable (so you could have a SCANsat image on half of a page, and something else on the other half).

Components are depth ordered - the first thing listed in a page is the "bottom" item, and each item after it is drawn above it.

```
MAS_BITMAP_FONT
{
	name = JSI_baseFont
	
	texture = JSI/RasterPropMonitor/Library/Fonts/baseFont
	fontDefinition = JSI/RasterPropMonitor/Library/Fonts/fontDefinition.txt
	fontSize = 16,32
}
```

This is how to load a RasterPropMonitor bitmap font into Avionics Systems.  `texture` and `fontDefinition` should look familiar.  `fontSize` tells MAS the pixel width and height of each character.  Once loaded, the font is selected by using `name` as the font (as shown in the last `TEXT` block of the previous example).

Changing pages is still being designed - the current plan is to use a MASComponent Collider Event with a method name like
`fc.SetMonitorPage(monitorID, "pageName")`, where the `pageName` is the name as listed above (such as "MASM-hello"), and the `monitorID` will either be a custom name defined in MASMonitor, or an automatic name (like "Monitor-%PROPID%").
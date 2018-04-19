PropConfig is a tool designed to automate prop generation.  It allows props to be grouped by arbitrary groups and output into separate folders based on those groups.  Within each group, PropConfig allows the definition of one or more Styles.  A Style is a collection of MODEL elements and [[MASComponent]] elements that defines common traits found in props.  Each element in a Style may be overridden in the prop config, and additional fields may be added by a prop to further customize it.

PropConfig uses XML files for input.  One or more XML files may be provided on the command line, ie. `PropConfig myprops.xml otherprops.xml`.

One caveat about PropConfig: it is a fairly dumb tool.  You can tell it to create MASComponent nodes that don't exist, and you can reference textures and models that don't exist.  Making it smart enough to handle these conditions would make it run slower, and it would mean that it must be updated at the same time that new features are added.

**NOTE:** Capitalization matters.  An element named `model` is not the same as an element named `MODEL`.

# XML Layout

An example of the PropConfig XML file can be found in the distribution under GameData/MOARdV/MAS_ASET. *TODO: Actually add it*

## Root Node

The root node must be named `PropConfig`:
```xml
<PropConfig>
  ...
</PropConfig>
```

## Prop Groups

A prop group is a collection of props that generally share common characteristics.  The most common case is putting all of the modular toggle switches in the same group.  Each prop group must include a `folder` attribute.  This folder tells PropConfig to write the config files for that prop group.  PropConfig creates these folders relative to the current working directory if they are not a full path.  A prop group can have any name for its element - PropConfig will display that name as part of its output, but the name has no further effect on prop generation.

The `folder` attribute may consist of a nested folder, eg "Switch_Toggle_Modular/aircraft".  *UNTESTED*

```xml
<ToggleSwitch folder="Switch_Toggle_Modular">
  ...
</ToggleSwitch>
```

Each prop group contains two categories of child elements: styles and props.

A style consists of a set of configuration values that are shared by multiple props.  The style provides a template that is used to build a prop's config file.

A prop defines an actual prop that will be created by PropConfig.  It consists of a name, a style, and overrides for nodes in the style.  Any field in a style may be overridden, and a prop may add additional fields to any prop.  In addition, it may add whole new MASComponent or MODEL nodes to the config file.

### Style

A Style defines the common values used in a particular style of prop.  It consists of one or more MODEL elements and any number of other elements that correspond to [[MASComponent]] nodes.  The style defines the default values for all of these common nodes.  A Prop may override these defaults.  Each style *must* include a `name` attribute so that PropConfig can identify it later.  The `name` may be any valid string.

```xml
<style name="MOARdV Power Switch">
  <MODEL>
    ...
  </MODEL>
  ...
</style>
```

### Prop

A Prop defines a single prop.  It consists of a name element, a style element, zero or MODEL override elements, and zero or more MASComponent override elements.

```xml
<prop>
  <name>MAS.toggle_ARRT_Power</name>
  <style>MOARdV Power Switch</style>
  <COLLIDER_EVENT id="0">
    <onClick>ARRT_TogglePower()</onClick>
  </COLLIDER_EVENT>
  <ROTATION>
    <variable>fc.GetPersistentAsNumber("MAS_ARRT_On")</variable>
  </ROTATION>
  <TEXT_LABEL id="0">
    <text>ON</text>
  </TEXT_LABEL>
</prop>
```

The name element may be any name that can be used for both a file name and a KSP prop name.  PropConfig will automatically replace any empty space (' ') with an underscore ('_') for the prop name, since ModuleManager is not able to parse whitespace in a name.  When creating the config file, PropConfig will replace any '.' characters with '_'.  In the example above, the prop is named "MAS.toggle_ARRT_Power".  The config file is named "MAS_toggle_ARRT_Power.cfg".

The style element names the Style that is used as a template for this prop.  If an invalid style is selected, PropConfig will skip the part.

### MODEL

Both Styles and Props may include MODEL elements.  A MODEL element is converted into a MODEL node in the config file.  Each MODEL element should include one `model` element, an optional `comment` element, and zero or more `texture` elements.  When more than one MODEL element is required in a prop (such as the ASET modular props), each MODEL element must be identified by an `id` attribute, which is an integer number.  If the `id` attribute is omitted, it defaults to 0.

```xml
<MODEL id="1">
  <comment>Basic toggle</comment>
  <model>ASET/ASET_Props/Control/Switch_Toggle_Modular/models/TgglLever_Type_5</model>
  <texture>Switch_TUMBLEDiffuse,ASET/ASET_Props/Control/Switch_Tumble/Switch_TUMBLEDiffuse</texture>
  <texture>Tggl_Cap_Diffuse,ASET/ASET_Props/Control/Switch_Toggle_Modular/models/Tggl_Cap_White</texture>
</MODEL>
```

In this case, the MODEL has an id of 1, so if a Prop needs to edit this MODEL for some reason, it will also need to use ```<MODEL id="1">```.

The above MODEL element results in the following output in the config file:
```
// Basic toggle
MODEL
{
  model = ASET/ASET_Props/Control/Switch_Toggle_Modular/models/TgglLever_Type_5
  texture = Switch_TUMBLEDiffuse,ASET/ASET_Props/Control/Switch_Tumble/Switch_TUMBLEDiffuse
  texture = Tggl_Cap_Diffuse,ASET/ASET_Props/Control/Switch_Toggle_Modular/models/Tggl_Cap_White
}
```
Although they are not included in this example, the MODEL options for `scale` and `rotation` may also be included in the XML script.

### MASComponent

Any element in a Style or Prop that is not named `MODEL` is treated as a MASComponent node.  The name of the node in the config file is exactly the same as the name of the element.  For instance, if the element is called ```<ROTATION>```, then the config file will include a node named `ROTATION`.
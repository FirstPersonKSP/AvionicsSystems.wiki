PropConfig is a tool designed to automate prop generation.  It allows props to be grouped by arbitrary groups and output into separate folders based on those groups.  Within each group, PropConfig allows the definition of one or more *Styles*.  A Style is a collection of MODEL nodes and MASComponent nodes that defines common traits found in props.  Each element in a Style may be overridden in the prop config, and additional fields may be added by a prop to further customize it.

PropConfig uses XML files for input.  One or more XML files may be provided on the command line, ie. `PropConfig myprops.xml otherprops.xml`.

One caveat about PropConfig: it is a fairly dumb tool.  You can tell it to create MASComponent nodes that don't exist, and you can reference textures and models that don't exist.  Making it smart enough to handle these conditions would make it run slower, and it would mean that it must be updated at the same time that new features are added.

**NOTE:** Capitalization matters.  A node named `model` is not the same as a node named `MODEL`, for instance.

# XML Layout

An example of the PropConfig XML file can be found in the distribution. *TODO: Actually add it*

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

### Style Node

A style node defines the common values used in a particular style of prop.  It consists of one or more `MODEL` elements and any number of other elements that correspond to MASComponent nodes.  The style defines the default values for all of these common nodes, which individual props may override later.  Each style *must* include a `name` attribute so that PropConfig can identify it later.  The `name` may be any valid string.

```xml
<style name="MOARdV Poewr Switch">
  ...
</style>

### Prop Node

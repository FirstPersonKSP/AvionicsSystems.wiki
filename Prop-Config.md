PropConfig is a tool designed to automate prop generation.  It allows props to be grouped by arbitrary groups and output into separate folders based on those groups.  Within each group, PropConfig allows the definition of one or more *Styles*.  A Style is a collection of MODEL nodes and MASComponent nodes that defines common traits found in props.  Each element in a Style may be overridden in the prop config, and additional fields may be added by a prop to further customize it.

PropConfig uses XML files for input.  One or more XML files may be provided on the command line, ie. `PropConfig myprops.xml otherprops.xml`.

One caveat about PropConfig: it is a fairly dumb tool.  You can tell it to create MASComponent nodes that don't exist, and you can reference textures and models that don't exist.  Making it smart enough to handle these conditions would make it run slower, and it would mean that it must be updated at the same time that new features are added.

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

```xml
<ToggleSwitch folder="Switch_Toggle_Modular">
  ...
</ToggleSwitch>
```

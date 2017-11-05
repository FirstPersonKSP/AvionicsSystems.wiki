The MASContextMenu is a Part Module that adds entries to the context menu of a part, allowing the player to trigger MAS functionality (including calling Lua scripts) without entering IVA.  Furthermore, the MASContextMenu includes actions, which allows the behaviors to be bound to action groups.

More than one MASContextMenu may be attached to a part.

A part that uses a MASContextMenu must also have a MASFlightComputer, or the context menu will not function.

```
MODULE
{
	name = MASContextMenu
	activateAction = fc.LogMessage("--- activateAction fired")
	activateText = Do Activate Action
	deactivateAction = fc.LogMessage("--- deactivateAction fired")
	deactivateText = Do Deactivate Action
}
```
* **name**: Required. MASContextMenu.
* **activateAction **: Optional.  Default is no action.  The MAS action that is triggered when the toggle transitions from off to on.
* **activateText **: Optional.  Default is "Activate".  The caption that is displayed when the toggle is off.
* **deactivateAction **: Optional.  Default is no action.  The MAS action that is triggered when the toggle transitions from on to off.
* **deactivateText **: Optional.  Default is "Deactivate".  The caption that is displayed when the toggle is on.

### Actions
![Action Image](http://imageshack.com/a/img923/4582/hGWXZf.png)

The actions for the MASContextMenu appear as above.  Note that when there are multiple MASContextMenu modules on a single part, there is no way to distinguish which menu is which.  They are displayed in the Editor in the same order that they appear in the part's config file.

### Context Menu
![Activate Context Menu](http://imageshack.com/a/img924/1112/SnSkIf.png)

When inactive, the context menu appears as above.  Note that the `activateText` in the configuration example appears directly over the button that toggles this context menu item.

![Deactivate Context Menu](http://imageshack.com/a/img924/8585/xsvZtU.png)

When active, the context menu appears as above.  Note that the `deactivateText` in the configuration example appears directly over the button instead.

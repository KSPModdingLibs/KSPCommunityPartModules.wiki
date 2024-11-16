# ModuleAutoCutDrogue
**Added in:** `v0.2.0`<br>
**Last Updated in:** `v0.2.0`
## Description
`ModuleAutoCutDrogue` is a part module orginally written by Jsolson for [Bluedog Design Bureau](https://github.com/CobaltWolf/Bluedog-Design-Bureau).<br>
This module automatically cuts other chutes on the vessel with this module that are marked as drogue chutes, as soon as one or more main parachutes deploy.
## Usage
### Config entries
Name: **`isDrogueChute`**<br>
Description: If the part this module is attached to is a drogue chute.<br>
Default Value: `false`<br><br>

Name: **`autoCutDrogue`**<br>
Description: If this main chute deploying should trigger drogue chutes to be cut (Also settable in PAW)<br>
Default Value: `true`<br><br>

### Examples
Drogue Chute:
```
MODULE
{
    name = ModuleAutoCutDrogue
    isDrogueChute = true
}
```
Main Chute:
```
MODULE
{
    name = ModuleAutoCutDrogue
}
```
***
<details>
<summary>Changelog</summary>
v0.2.0:<br>
- Added ModuleAutoCutDrogue, Adapted with permission from Bluedog Design Bureau.<br>
- UI Localisation.<br>
- Improved performance of ModuleAutoCutDrogue by harmony patching events to fire when the chutes deploy instead of polling every frame.<br>
</details>
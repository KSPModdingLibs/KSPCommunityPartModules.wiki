# ModuleCoPFollowTransform - DEPRECATED
**Added in:** `v0.1.0`<br>
**Last Updated in:** `v0.2.0`<br>
**Removed in:** `v0.5.0`
## Description
`ModuleCoPFollowTransform` is a part module orginally written by SofieBrink for KSPCPM.<br>
This module makes a part's CoP (Center of Pressure) Offset automatically follow a transform as defined in the config file.
<br><br>**WARNING** This module is deprecated and will be removed, please use `ModuleCenterFollowTransform` instead!
## Usage
### Config entries
Name: **`transformName`**<br>
Description: The name of the transform that should be followed.<br>
Default Value: none<br><br>

### Example
```
MODULE
{
    name = ModuleCoPFollowTransform
    transformName = canopy
}
```
***
<details>
<summary>Changelog</summary>
v0.5.0:<br>
- Permanently removed ModuleCoPFollowTransform as it has been superceded by ModuleCenterFollowTransform.<br>
v0.3.0:<br>
- Deprecated ModuleCoPFollowTransform in favour of ModuleCenterFollowTransform.<br>
v0.2.0:<br>
- Updated ModuleCoPFollowTransform to make better use of part prefabs while still supporting B9PS OnLoad calls.<br>
v0.1.0:<br>
- Added ModuleCoPFollowTransform.<br>
</details>
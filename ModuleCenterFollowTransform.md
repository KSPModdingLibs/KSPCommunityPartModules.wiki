# ModuleCenterFollowTransform
**Added in:** `v0.3.0`<br>
**Last Updated in:** `v0.3.0`
## Description
`ModuleCenterFollowTransform` is a part module orginally written by SofieBrink & JonnyOThan for KSPCPM.<br>
This module makes a part's CoP (Center of Pressure), CoM (Center of Mass) or CoL (Center of Lift) Offset automatically follow a transform as defined in the config file.
## Usage
### Config entries
Name: **`transformName`**<br>
Description: The name of the transform that should be followed.<br>
Default Value: none<br><br>

Name: **`enableCoP`**<br>
Description: If the CoPOffset should follow the transform<br>
Default Value: `false`

Name: **`enableCoM`**<br>
Description: If the CoMOffset should follow the transform<br>
Default Value: `false`

Name: **`enableCoL`**<br>
Description: If the CoLOffset should follow the transform<br>
Default Value: `false`

### Example
BoringCrewServices Main Parachutes
```
MODULE
{
    name = ModuleCenterFollowTransform
    enableCoP = true
    transformName = canopy
}
```
StarshipExpansionProject Flaps
```
MODULE
{
    name = ModuleCenterFollowTransform
    enableCoP = true
    enableCoL = true
    transformName = CoL
}
```
***
<details>
<summary>Changelog</summary>
v0.3.0:<br>
- Added ModuleCenterFollowTransform.<br>
</details>
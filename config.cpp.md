# config.cpp

## General entries:

| Property | Description |
| --- | --- |
| scope | 0 = private (not spawnable, usually used for base classes to inherit from) - 1 = protected (mainly used for static items such as Buildings) - 2 = public (spawnable via admin tools, Mission files (CE) etc...) |
| displayName | Name you see ingame as player when pointing at item |
| descriptionShort | Description of item |
| Model | path to p3d file of item |
| weight | How much the item weights when in hands or inventory of Player (in grams) |
| itemSize | Inventory item size |
| itemBehaviour | 0 = heavy item; 1= onehanded item; 2 = twohanded item |
| inventorySlot | slot name of item |
| rotationFlags | placement rotation value when item spawns in World. Default is 0. Unfortunately, there is no further official information. |
| physLayer | Should item have collision? "item_large" = collision - "item_small" - NO collision |


## Additional Info:

| repairableWithKits | Description |
| --- | --- |
| 1 | WeaponCleaningKit |
| 2 | SewingKit |
| 3 | LeatherSewingKit |
| 4 | Whetstone |
| 5 | DuctTape |
| 6 | TireRepairKit |
| 7 | ElectronicRepairKit |
| 8 | EpoxyPutty |
| 9 | not defined - assuming it was PipeWrench until Patch 1.19 |
| 10 | Blowtorch |

<details>
<summary>Vehicle</summary>

# Vehicle
</details>

<details>
<summary>Car Doors</summary>

# Car Doors

## DamageSystem:

> NOTE

> If your Door has more than 1 Damagezone, you should subdivide them into "DamageZones" in your config.cpp. The Landrover sample is setup this way.
> This way you can define multiple damagezones for 1 item. In this example we have the Door and the Window separated.
> 'class GlobalHealth' contains the Main Health of the item, while 'class DamageZones' contains each Damage Zone. class Door and class Window.

| Property | Description |
| --- | --- |
| hitpoints | Health of item |
| fatalInjuryCoef | float; -1 = DamageZone will not affect Entity/Item if ruined. If value is > 0 then the Items GlobalHealth will be directly affected and can despawn if said DamageZone is ruined. For Doors,  |
| transferToGlobalCoef | Received Damage will be transferred to GlobalHealth multiplied by coef |
| componentNames | DamageZone component selection name in p3d |

</details>

<details>
<summary>Wheels</summary>

# Wheels

## General entries:

| Property | Description |
| --- | --- |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

</details>
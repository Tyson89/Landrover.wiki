# config.cpp

> [!IMPORTANT]
> Before you continue, make sure your Wheel is properly centered!
> In Object Builder, click "Structure" ---> "Center All"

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
| repairableWithKits | With which repairing Item can this Item be repaired - see list below. |
| repairCosts | integer; How much (in %) should repair Kit quantity be reduced after use. |

## 'repairableWithKits' Info:

| value | Description |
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

| Property | Description |
| --- | --- |
| frontReflectorMatOn | Path to Material (rvmat) when Front lights are on |
| frontReflectorMatOff | Path to Material (rvmat) when Front lights are off |
| brakeReflectorMatOn | Path to Material (rvmat) of Break lights when pressing Breaks |
| brakeReflectorMatOff | Path to Material (rvmat) when Break lights are off |
| TailReflectorMatOn | Path to Material (rvmat) of Back lights when Front lights are on |
| TailReflectorMatOff | Path to Material (rvmat) of Back lights when Front lights are off |
| ReverseReflectorMatOn | Path to Material (rvmat) of Reverse lights when shifting in reverse |
| ReverseReflectorMatOff | Path to Material (rvmat) when Reverse lights are off |
| dashboardMatOn | Path to Material (rvmat) of Dashboard when Front lights are on |
| dashboardMatOff | Path to Material (rvmat) of Dashboard when Front lights are off |
| fuelCapacity | Capacity of Fuel Tank in Liter |
| fuelConsumption | No official documentation/information. A good advice is to orient yourself on Vanilla Vehicle Values. |


## class Crew

| Property | Description |
| --- | --- |
| actionSel | selection in View Geometry to enter the seat you're looking on. |
| proxyPos | Which Proxy selection is part of it |
| getInPos | Memory Point selection name to get the position to enter the seat |
| getInDir | Memory Point selection name to get direction to enter the seat |
| isDriver | integer; 0 or 1; Default 0. Only needed in class Driver |

## DamageSystem

| Property | Description |
| --- | --- |
| displayName | Dispalyname of DamageZone Component you're looking at ingame |
| memoryPoints | array; Memory Point selection of Damage Zone |
| componentNames | array; View/Fire Geometry selection of Damage Zone |
| transferToGlobalCoef | Received Damage will be transferred to GlobalHealth multiplied by coef |
| fatalInjuryCoef | float; -1 = DamageZone will not affect Vehicle if ruined. If value is > 0 then the Vehicles GlobalHealth will be directly affected and can despawn if said DamageZone is ruined. Should only be > 0 in class Engine |
| transferToZonesNames | array; To which DamageZones should received damage be transferred |
| transferToZonesCoefs | array; Received Damage will be transferred to selected Zone multiplied by coef |
| inventorySlots | array; To which Attachment should received damage be transferred |
| inventorySlotsCoefs | array; Received Damage will be transferred to selected Attachment multiplied by coef |

</details>

<details>
<summary>Car Doors</summary>

# Car Doors

## DamageSystem

> NOTE

> If your Door has more than 1 Damagezone, you should subdivide them into "DamageZones" in your config.cpp. The Landrover sample is setup this way.
> This way you can define multiple damagezones for 1 item. In this example we have the Door and the Window separated.
> 'class GlobalHealth' contains the Main Health of the item, while 'class DamageZones' contains each Damage Zone. class Door and class Window.

| Property | Description |
| --- | --- |
| hitpoints | Health of item |
| fatalInjuryCoef | float; -1 = DamageZone will not affect Entity/Item if ruined. If value is > 0 then the Items GlobalHealth will be directly affected and can despawn if said DamageZone is ruined. |
| transferToGlobalCoef | Received Damage will be transferred to GlobalHealth multiplied by coef |
| componentNames | DamageZone component selection name in p3d |

</details>

<details>
<summary>Wheels</summary>

# Wheels

## General entries

| Property | Description |
| --- | --- |
| radiusByDamage | array; Wheel radius depending on Damage State. First value is damage value, second the radius value and so on... |
| radius | To get the correct radius of the Wheel, we must open the P3D of the actual Wheel. Click on the "Select Vertices" button at the top. Now select the vertices furthest down or up and press SHIFT + E. What we need is the value of the Y axis, in the case of our Landerover it is "0.451". Make sure to not use minus values when adding it into the config. |
| width | To get the correct width of the Wheel, we must open the P3D of the actual Wheel. Click on the "Select Vertices" button at the top. Now select the vertices furthest to the right or left and press SHIFT + E. What we need is the value of the X axis, in the case of our Landerover it is "0.142". Make sure to not use minus values when adding it into the config. |
| tyreOffroadResistance | float; range: 0.0 - 1.0; A value of 1.0 will give a Vehicle the best traction offroad. A value of 0.0 the worst. The best value depends on the Vehicle type. |
| tyreGrip | float; range: 0.0 - 1.0; General 'Grip' of Wheels when driving. The higher the more grip. |
| tyreRollResistance | float; range: 0.0 - 1.0; How much the Wheels will resist to roll when moving. |


</details>
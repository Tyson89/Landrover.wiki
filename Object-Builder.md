# LODs

> [!IMPORTANT]
> Make sure your Vehicle is centered on the X Axis!

Example:

![positionX](https://github.com/user-attachments/assets/532f45f3-26f3-4c51-9a24-0317cf2ad0a8)

> [!IMPORTANT]
> Make sure your Vehicle is correctly positioned on the Y Axis!

Example:

![positionY](https://github.com/user-attachments/assets/9d3439cd-9b17-4b65-bb3d-767579329f37)

> [!IMPORTANT]
> Fire Geometry!
- You will need a Fire Geometry!
- You might have imported a few items without an actual Fire Geometry and got away with it.
- You will not get away with it when importing a Vehicle!


## Resolution

![Screenshot 09-02-2024 17 44 38](https://github.com/user-attachments/assets/944bca77-55b2-44ed-8451-e741b6131494)

**TBD**

---

## Geometry

![Geometry](https://github.com/user-attachments/assets/3ec01849-561d-4648-942e-f916fa2f83a5)

> [!NOTE]
> It is not necessary to add any Proxies into Geometry LOD.
> Proxies will not animate + will not have any collision on Vehicles Geometry LOD.

Important things to check:

- [x] Convex Components
- [x] Property Name "autocenter" and value "0"
- [x] Simple Shape - No unnecessary components.
- [x] Applied a Mass on ALL components
- [x] Wheel hubs present and selections assigned
- [x] Center of Mass

__**Checking Convexity**__

- Structure --> Convexity --> Find Non-Convexities
- Structure --> Topology --> Find Non-Closed

__**Checking Wheel Hubs**__

**Wheel Hub components must be present with the following selection Names:**

![hubs](https://github.com/user-attachments/assets/ae6f20f6-1771-49ec-aa8e-96efd979409b)

| Hub | Selection Name |
| --- | --- |
| Front Left | wheel_1_1_damper_land |
| Front Right | wheel_2_1_damper_land |
| Back Left | wheel_1_2_damper_land |
| Back Right | wheel_2_2_damper_land |

__**Adjusting Center of Mass**__

- Adjusting the Center of Mass is very important for the stability of the Vehicle.
- If the Center of Mass is leaning too much to the right or left, then you will notice this In-game when driving.
- You must make sure your Vehicle is centered on the X Axis!

> [!TIP]
> You have to disable DirectX to see the center of Mass:

![centerofmass](https://github.com/user-attachments/assets/ca430662-7954-46d3-97d4-7bfbc080fd57)

---

## Memory

![Memory](https://github.com/user-attachments/assets/2bb36470-914c-4437-ab8b-2b9d649cf35d)

**Memory Points:**

> [!TIP]
> Many Memory Points are references for Selections (Components) in View and/or Fire Geometry.
> An easy way to create Memory Points from their references from other LOD's is to do it like in the following example:

**In this example we assume you already made all "dmgZone" components in Fire Geometry.**

1. Copy all "dmgZone" selections.
2. Make a new "Edit" LOD.
3. Paste them in there,
4. Delete all "Component01" "Component02" etc selection Names. Only the selection Names, not the actual components!
5. Now you should only see "dmgZone" Selection Names.
6. Click on one, then press `CTRL + D`
7. This will merge all selected components into one memory point.
8. Repeat with the rest until you only have Memory Points left.
9. Copy all into your Memory LOD
10. Profit! You now have all necessary Memory Points easy and quick + on their correct locations!


| Memory Point | Selection Name |
| --- | --- |
| dial_temp_axis | Axis for the Temperature Dial used in model.cfg |
| fuel_1_axis | Axis for the Fuel Dial used in model.cfg |
| mph_axis | Axis for the MPH Dial used in model.cfg |
| rpm_axis | Axis for the RPM Dial used in model.cfg |
| dmgZone_back | Damage Zone Back "Bumper" |
| dmgZone_engine | Damage Zone Engine |
| dmgZone_chassis | Damage Zone Chassis |
| dmgZone_front | Damage Zone Front "Bumper" |
| dmgZone_roof | Damage Zone Roof |
| dmgZone_fender_1_1 | Damage Zone Fender Front Left |
| dmgZone_fender_2_1 | Damage Zone Fender Front Right |
| dmgZone_fender_1_2 | Damage Zone Fender Back Left |
| dmgZone_fender_2_2 | Damage Zone Fender Back Right |
| dmgZone_windowFront | Damage Zone Front Window |
| dmgZone_fuelTank | Damage Zone Fuel Tank |
| dmgZone_lights_1_1 | Damage Zone Front Left Light |
| dmgZone_lights_2_1 | Damage Zone Front Right Light |
| doors_codriver_axis | Axis for the Co Driver Door to Animate when Opening or Closing used in model.cfg |
| doors_driver_axis | Axis for the Driver Door to Animate when Opening or Closing used in model.cfg |
| doors_hood_axis | Axis for the Hood to Animate when Opening or Closing used in model.cfg |
| doors_trunk_axis | Axis for the Trunk to Animate when Opening or Closing used in model.cfg |
| drivewheel_axis | Axis for the Steering Wheel to animate when turning used in model.cfg |
| drown_engine | This Memory Point is very important! If Water In-Game reaches the local position of this point, the Engine will start to receive damage from Water. If this Memory Point is not defined, vector "0 0 0" is being applied. You do not want this.|
| Engine | location of the Engine |
| light_1_2 | Rear Left Light location |
| light_2_2 | Rear Right Light location |
| light_left | Starting point of Front Left light |
| light_left_dir | Point being used from "light_left" to calculate the direction |
| light_right | Starting point of Front Right light |
| light_right_dir | Point being used from "light_right" to calculate the direction |
| light_reverse | Reverse Light location |
| seat_driver | Driver Seat position |
| seat_codriver | Co Driver Seat position |
| seat_cargo1 | Cargo1 Seat position |
| seat_cargo2 | Cargo2 Seat position |
| seat_cargo3 | Cargo3 Seat position |
| seat_cargo4 | Cargo4 Seat position |
| seat_cargo5 | Cargo5 Seat position |
| seat_cargo6 | Cargo6 Seat position |
| pos_driver | Driver Seat Get-In position a Player must stand close to. Defined in config.cpp --> class Crew |
| pos_driver_dir | Direction to get in Driver Seat. Defined in config.cpp --> class Crew |
| pos_codriver | Co Driver Seat Get-In position a Player must stand close to. Defined in config.cpp --> class Crew |
| pos_codriver_dir | Direction to get in Co Driver Seat. Defined in config.cpp --> class Crew |
| pos_cargo | Cargo Seat Get-In position a Player must stand close to. Defined in config.cpp --> class Crew |
| pos_cargo_dir | Direction to get in Cargo Seat. Defined in config.cpp --> class Crew |
| seat_con_1_1 | Condition Point for "seat_driver". Defined in Vehicle's script --> GetDoorConditionPointFromSelection |
| seat_con_2_1 | Condition Point for "seat_codriver". Defined in Vehicle's script --> GetDoorConditionPointFromSelection |
| seat_con_1_2 | Condition Point for "seat_cargo1". Defined in Vehicle's script --> GetDoorConditionPointFromSelection |
| wheel_1_1 | Position of Front Left Wheel |
| wheel_2_1 | Position of Front Right Wheel |
| wheel_1_2 | Position of Back Left Wheel |
| wheel_2_2 | Position of Back Right Wheel |
| wheel_1_1_axis | Axis for the Front Left Wheel to rotate when driving. Must be very precise! |
| wheel_2_1_axis | Axis for the Front Right Wheel to rotate when driving. Must be very precise! |
| wheel_1_2_axis | Axis for the Back Left Wheel to rotate when driving. Must be very precise! |
| wheel_2_2_axis | Axis for the Back Right Wheel to rotate when driving. Must be very precise! |
| wheel_1_1_steering_axis | Axis for the Front Left Wheel when steering |
| wheel_2_1_steering_axis | Axis for the Front Right Wheel when steering |
| wheel_1_1_damper_axis | Axis for the Front Left Damper to animate |
| wheel_2_1_damper_axis | Axis for the Front Right Damper to animate |
| wheel_1_2_damper_axis | Axis for the Back Left Damper to animate |
| wheel_2_2_damper_axis | Axis for the Back Right Damper to animate |

---

## View Geometry

![ViewGeo](https://github.com/user-attachments/assets/5435f47d-b002-46df-9c37-4020f68572c8)

**TBD**

---

## Fire Geometry

![FireGeo](https://github.com/user-attachments/assets/3141a805-41f8-491c-a0f2-f7df05dadd90)

**TBD**

---

# Proxies

## Driver and Passengers

- We simply need 2 empty p3d's which we will place preferably in the `proxy` folder.

![Screenshot 09-02-2024 17 56 23](https://github.com/user-attachments/assets/f1bc0db7-c749-45e7-b1af-e33b4ea9666f)

- In the p3d, we make sure that each Proxy has the correct selection name assigned:

![proxy_selections](https://github.com/user-attachments/assets/50adac1d-8e81-49e1-93cc-a1489211b378)

- These need to be present in the following LOD's:

- Resolution LOD
- View Geometry
- Fire Geometry

## Doors and Wheels

- Doors and Wheels proxies are also located in the `proxy` folder for this example (see first screenshot)

- In the p3d, we make sure that each Proxy has the correct selection name assigned:

![proxy_selections2](https://github.com/user-attachments/assets/ff866286-4473-4cda-9053-ab3b1bd47724)

- These need to be present in the following LOD's:

- Resolution LOD
- View Geometry
- Fire Geometry

## Vanilla Attachments

- Vehicle parts to be used as proxies are located under `\DZ\vehicles\parts\`

- In the p3d, we make sure that each Proxy has the correct selection name assigned:

![radiator](https://github.com/user-attachments/assets/de1b4c99-f1a7-472d-a9e4-d70d303cbad8)

- In this example, we only use the Car Radiator. But of course you can (and should) use the Battery and Spark Plug etc aswell, if your Vehicle has space for them.

**Assigned selection names must be:**

| Item | Selection Name |
| --- | --- |
| Car Radiator | CarRadiator |
| Car Battery | CarBattery |
| Truck Battery | TruckBattery |
| Spark Plug | SparkPlug |
| Glow Plug | GlowPlug |
| Relector | Reflector_1_1 |
| Relector | Reflector_2_1 |


**These can be present in the following LOD's:**

- Resolution LOD
- View Geometry
- Fire Geometry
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

## Memory

![Memory](https://github.com/user-attachments/assets/2bb36470-914c-4437-ab8b-2b9d649cf35d)

**TBD**


## View Geometry

![ViewGeo](https://github.com/user-attachments/assets/5435f47d-b002-46df-9c37-4020f68572c8)

**TBD**


## Fire Geometry

![FireGeo](https://github.com/user-attachments/assets/3141a805-41f8-491c-a0f2-f7df05dadd90)

**TBD**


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
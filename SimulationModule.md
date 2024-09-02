> [!IMPORTANT]
> Bohemia has a Vehicle Configuration Documentation available here: https://community.bistudio.com/wiki/DayZ:Vehicle_Configuration

> [!NOTE]
> In here i will try to explain what is not covered on the official Documentation (yet).
> Some hints and some detailled explanations were given by cznickl3ss which were shared in Enfusion Modders Discord.

<details>

<summary>class Engine</summary>

# class Engine

| Property | Description |
| --- | --- |
| torqueCurve | The torqueCurve will define how much torque (in Newton Meters) will be used with how much rpm. example: torqueCurve[]={650,0,850,110,1200,150,2500,200,4350,160,7300,0}; The first number is the rpm, the second the amount of torque applied.|
| inertia | Inertia is pretty much self-explanatory. The amount of Inertia you should define, depends on what kind of Vehicle you will import. If it's a Racing Car, then it should have a low value, if it's a old Truck (example: Vanilla V3S) it should have a high value. Play around and test with it. |
| frictionTorque | The minimum friction torque (Nm) which will always be applied by the engine. |
| rollingFriction | Coefficient multiplied by the frictionTorque. |
| viscousFriction | Coefficient multiplied by the frictionTorque squared. |
| rpmIdle | How much rpm when Vehicle is in Idle state. |
| rpmMin | How much rpm is needed for the Vehicle to start moving. This value must be more than rpmIdle. |
| rpmClutch | Could also be described as "Shift speed" It's basically the engine RPM the engine runs at all the time under load due to the properties of the clutch system. |
| rpmRedline | The rpm value where the redlining will start. |

__**Additional Info about torqueCurve**__

To give you a better understanding, you could also format it like this:

```
torqueCurve[]=
{
    650,0,
    850,110,
    1200,150,
    2500,200,
    4350,160,
    7300,0
};
```

*The first number is the rpm, the second the amount of torque applied.*

</details>

<details>

<summary>class Clutch</summary>

# class Clutch

| Property | Description |
| --- | --- |
| maxTorqueTransfer | Maximal torque in Nm that the clutch can transfer before it starts to slip. |
| uncoupleTime| Time in seconds to disengage clutch. |
| coupleTime| Time in seconds to engage clutch. |

</details>

<details>

<summary>class Gearbox</summary>

# class Gearbox

| Property | Description |
| --- | --- |
| type| Manual or Automatic Gearbox. Supported are: "GEARBOX_MANUAL" and "GEARBOX_AUTOMATIC" |
| reverse| The gearbox has one reverse gear ratio so the car can go backwards. |
| ratios| Forward gear ratios. Connects engine and driveline. Simply put, it is a set of gears that allow the rotational speed of the driveline to be varied while maintaining RPM of the engine within its effective range.  |

</details>

<details>

<summary>class CentralDifferential</summary>

# class CentralDifferential

> [!NOTE]
> Valid only for AWD and 642 drivetrains. It is the differential connecting gearbox with the rest of the driveline.

> [!INFO]
> The gear ratio has a significant impact on a vehicle's acceleration. A lower gear ratio will result in a slower acceleration than a gear ratio that is > higher.
> It will also allow a vehicle to reach a higher top speed. If you're looking to improve acceleration, a numerically higher gear ratio is the way to go.
> This is because a higher gear ratio will provide more torque to the wheels, allowing the vehicle to accelerate faster.

| Property | Description |
| --- | --- |
| ratio| Manual or Automatic Gearbox. Supported are: "GEARBOX_MANUAL" and "GEARBOX_AUTOMATIC" |
| type| The gearbox has one reverse gear ratio so the car can go backwards. |

</details>

<details>

<summary>class Axles</summary>

# class Axles

| Property | Description |
| --- | --- |
| wheelHubMass | This value is in KG (Kilogram) and will only apply if no Wheel is attached. |
| wheelHubRadius | Actual radius of the Wheel Hub to prevent that the Vehicle will sink into the ground when no Wheel is attached. To get the correct radius of the Wheel Hub, we must open the P3D of the Vehicle itself. Click on the "Select Vertices" button at the top. Go into Geometry LOD. The Wheel Hub should be named "wheel_1_1_damper_land", "wheel_2_1_damper_land" etc. Choose one. Now select the vertices furthest down or up of the actual hub and press SHIFT + E. What we need is the value of the Y axis, in the case of our Landerover it is "0.284". Make sure to **not** use minus values when adding it into the config. If your Rear Hubs don't have the same height than your Front Hubs, then do it again for them. |
| stiffness | Stiffness is the force in Newtons per Meter that acts per unit length of the Suspension System. Depending on your Weight (Mass) you set in your Vehicles Geometry LOD, this entry may vary, as it needs to overcome the Kilogram that is going down by the force of gravity. |
| compression and damping | Compression and Damping are both set directly in Newtons and they are forces that try to act against the suspension movement. A good start would be: compression = stiffness / 10 ; damping = compression * 3. Those are just starting points but you'll have to play with these values and see how the vehicle moves / feels. |
| travelMaxUp and travelMaxDown | travelMaxUp and travelMaxDown are describing how far the wheel can go up/down from the modelled position for the Simulation. Both represent the vertical movement of the wheels. |

</details>
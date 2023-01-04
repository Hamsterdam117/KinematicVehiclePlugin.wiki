<img align="right" width="25%" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/InteriorHandler_Node.png">

The Interior Handler Node animates the interior controls of the vehicle: the steering wheel, pedals, handbrake and gear stick or paddle shifters. The handbrake is effectively treated as a pedal so has all the same config variables as the pedals. If pedals are hinged from above rather than the floor of the car, the rotation axis can contain a -1 to reverse the direction of rotation.

<br clear="right"/>

## Pedals and Handbrake

<img align="right" width="50%" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/InteriorHandler_Pedals.png">

Each pedal has the following variables:

* Bone Reference - The bone to use for this pedal.
* Range of Motion - The rotational range of this pedal that gets mapped to the 0->1 input (in degrees).
* Rotation Axis - The axis to use for the rotation of this pedal.

<br clear="right"/>

## Steering Wheel

<img align="right" width="50%" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/InteriorHandler_SteeringWheel.png">

The steering wheel has the following variables:

* Steering Wheel Bone Reference - The bone to use for the steering wheel.
* Range Of Motion - The rotational range to use for steering that gets mapped to the 0->1 input (in degrees).

<br clear="right"/>

## Gear Changing
<br clear="right"/>
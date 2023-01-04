The Wheel Handler node animates the wheels of the vehicle for driving, steering and suspension travel. As the wheel bones are referenced in the KVehicleDynamicsDataAsset, all data needed to animate is accessed automatically, so the node setup is straightforward.

This node also supports wheel knuckle bones, for if the vehicle mesh has brake callipers for example. This allows the knuckle bone to move with steering and suspension, but allows the wheel to roll separately when driving. 

<p align="center">
  <img align="center" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/WheelHandler_GroupedImage.png">
</p>

<img align="right" width="30%" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/LateralSuspensionTravel.png">
<br />
If the vehicle mesh also has visible suspension arm bones (animated using the Chassis Handler Node), you may want the suspension travel to move realistically inwards to appear to be connected to the arm bone (see image on the right). There is an option to change the rotation axis of this swinging motion if the vehicle has a trailing arm suspension.

<br /><br />
Each wheel in the Wheel Bones Array has 4 variables:

* Wheel Bone - A Bone Reference to use for this wheel. This must be the same as one of the wheels in the Dynamics Data Asset for this vehicle.
* Optional Knuckle Bone - A Bone Reference to use for the wheel's knuckle (if it has one).
* Optional Suspension Arm Length - The length of arm to use for the inward pivoting of the suspension (if needed). This may require some tweaking to get it to look right.
* Optional Suspension Rotation Axis - The axis of rotation to use for the suspension pivoting motion. By default, 1 is set in the X axis, but trailing arms would want the 1 to be in the Y axis.
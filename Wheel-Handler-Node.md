The wheel handler node animates the wheels of the vehicle for driving, steering and suspension travel. As the wheel bones are referenced in the KVehicleDynamicsDataAsset, all data needed to animate is accessed automatically, so the node setup is straightforward.

<p align="center">
  <img align="center" width="60%" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/WheelHandler_GroupedImage.png">
</p>

<img align="right" width="30%" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/LateralSuspensionTravel.png">

This node supports any number of wheels with wheel knuckle bones, for if the vehicle mesh has brake callipers for example. This allows the knuckle bone to move with steering and suspension, but allows the wheel to roll separately when driving. If the vehicle mesh also has visible suspension arm bones, you may want the suspension travel to move realistically inwards to appear to be connected to the arm bone (see image on the right). There is an option to change the rotation axis of this swinging motion if the vehicle has a trailing arm suspension.
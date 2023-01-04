<img align="right" width="25%" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/ChassisHandler_Node.png">

The Chassis Handler node animates the exterior components of the vehicle such as suspension and steering rods. Many of the bones have options for if the bone is parented to a connecting bone, which is recommended if possible, as the animation will not have to do the manual positioning of these bones that it has to do otherwise. There are also options to change the axis for a lot of the bone rotations to support different skeleton setups.

<br clear="right"/>
<br />

## Steering Rods
<img align="right" width="40%" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/ChassisHandler_SteeringRods.png">

The steering rod bone should be located at the joint where it connects to the wheel knuckle, pointing inward on the (Unreal's) Y axis, where the X axis forwards is the direction the car is facing (and Z axis is up). It is also recommended to have the bone parented to the knuckle bone (but not required) so that the bone's position is handled already from the Wheel Handler node. Each element of the Steering Rods array has 4 variables:

* Steering Rod Bone Reference - A bone reference to use for the steering rod.
* Wheel Bone Reference - The wheel (NOT the knuckle) bone that this steering rod is for.
* Is Parented To Knuckle - Whether the steering rod bone is parented to the wheel's knuckle bone in the skeleton tree.
* Central Connection Offset - An offset in the Y axis from the centre of the vehicle to use as the connection point for the steering rod. May require tweaking for best results.

<br clear="right"/>

## Suspension Types
<img align="right" width="40%" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/ChassisHandler_SuspensionType.png">
The chassis handler node currently supports two types of suspension, wishbone suspension and fixed axle suspension. The EKSuspensionType enum changes between them and shows the appropriate configuration options. Not all bones need to be filled in for the animation, you can choose only the bones you want to animate.

<br clear="right"/>

## Wishbone Suspension
<img align="right" width="50%" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/ChassisHandler_WishboneSuspension.png">

The wishbone suspension type can be used for several types of independent suspension, such as double wishbone, MacPherson strut and trailing arm suspensions. It is worth noting that as the spring on the MacPherson strut suspension is attached to the knuckle rather than a wishbone, there is no need for the Spring Anim Data to be used for this type of suspension, as the knuckle movement should handle the lower spring bone, and the upper spring bone is fixed to the chassis. 

The wishbones rotate using target sockets on the mesh, which can be added in Unreal Engine to the vehicle's skeleton. These should be placed on the knuckle bone at the point where the wishbone connects to the knuckle, but may need to be adjusted so the wishbone lines up correctly when animating.

Each element of the Wishbone Suspension array has the following variables:

* Wheel Bone Reference - The wheel (NOT the knuckle) bone that this suspension data is for.
* Upper Wishbone Bone Reference - A bone reference to use for the upper wishbone (if necessary).
* Upper Wishbone Connection Socket - The name of the target socket to use for the upper wishbone (if necessary).
* Lower Wishbone Bone Reference - A bone reference to use for the lower wishbone (if necessary).
* Lower Wishbone Connection Socket - The name of the target socket to use for the lower wishbone (if necessary).
* Wishbone Rotation Axis - Allows you to change the axis of the wishbone's rotation. Defaults to the rotation of a side-facing wishbone, however, a trailing arm might use the rotation axis (0, 1, 0) instead.
* Spring Anim Data - Used if the spring-damper system is attached to a wishbone.
  * Upper Spring Bone Reference - A bone reference to use for the upper part of the spring (attached to the vehicle frame).
  * Lower Spring Bone Reference - A bone reference to use for the lower part of the spring (attached to a wishbone).
  * Is Spring Parented to Wishbone - Whether the lower spring bone is parented to the wishbone it is attached to in the skeleton tree.
  * Spring Attached to Upper Wishbone - Boolean to determine which wishbone the lower spring is attached to (false for lower, true for upper).
* Optional Drive Shaft - If the wheel is a driving axle, it may have a drive shaft bone that connects to the wheel knuckle. Use this bone reference if the drive shaft bone is not parented to the wheel knuckle and needs to be moved manually.


<br clear="right"/>

## Fixed Axle Suspension
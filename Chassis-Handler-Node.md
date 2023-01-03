<img align="right" width="25%" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/ChassisHandler_Node.png">

The Chassis Handler node animates the exterior components of the vehicle such as suspension and steering rods. Many of the bones have options for if the bone is parented to a connecting bone, which is recommended if possible, as the animation will not have to do the manual positioning of these bones that it has to do otherwise. There are also options to change the axis for a lot of the bone rotations to support different skeleton setups.

<br clear="right"/>
<br />

## Steering Rods
<img align="right" width="40%" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/ChassisHandler_SteeringRods.png">

<br clear="right"/>

## Suspension Types
<img align="right" width="40%" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/ChassisHandler_SuspensionType.png">
The chassis handler node currently supports two types of suspension, wishbone suspension and fixed axle suspension. The EKSuspensionType enum changes between them and shows the appropriate configuration options. Not all bones need to be filled in for the animation, you can choose only the bones you want to animate.

<br clear="right"/>

## Wishbone Suspension
<img align="right" width="50%" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/ChassisHandler_WishboneSuspension.png">

<br clear="right"/>

## Fixed Axle Suspension
This plugin provides it’s own solution for vehicle animation. To add animation to the vehicles, an animation blueprint descended from KVehicleAnimInstance is needed as it provides 3 nodes to use depending on the level of animation detail required for the vehicle:

<img align="right" width="75%" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/AnimGraphNodes.png">
<br />

* [Wheel Handler Node](./Wheel-Handler-Node)
* [Chassis Handler Node](./Chassis-Handler-Node)
* [Interior Handler Node](./Interior-Handler-Node)

<br clear="right"/>
<br />

Any extra details may need to be animated separately, however, the KVehicleAnimInstance class provides a GetVehicle node which allows you to get the vehicle's state data if needed for the animations.

<img align="center" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/GetVehicleStateDataNode.png">
<br /><br />

Also, a few extra things to animate I show in [Further Animation](./Further-Animation).
This plugin provides it’s own solution for vehicle animation. To add animation to the vehicles, an animation blueprint descended from KVehicleAnimInstance is needed as it provides 3 nodes to use depending on the level of animation detail required for the vehicle:

* [Wheel Handler Node](./Wheel-Handler-Node)
* [Chassis Handler Node](./Chassis-Handler-Node)
* [Interior Handler Node](./Interior-Handler-Node)

Any extra details may need to be animated separately, however, the KVehicleAnimInstance class provides a GetVehicle node which allows you to get the vehicle's state data if needed for the animations.

![Get Vehicle Node with the Get Vehicle State Data Node](/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/GetVehicleStateDataNode.png)

Also, a few extra things to animate I show in [Further Animations](./Further-Animations).
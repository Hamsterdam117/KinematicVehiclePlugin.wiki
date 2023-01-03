## Radiator Fan
A simple consistently rotating radiator fan can be created with the following nodes in the event graph and animation graph. Getting the engine RPM can be used to change the speed of the fan based on the engine to make it more realistic.

<img align="center" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/RadiatorFan_GroupedImage.png">

## Jointed Steering Column

<img align="right" width="35%" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/SteeringColumn.png">

For vehicles that have an exposed steering column, animating the column bones to match the steering wheel can be achieved with the “Apply a Percentage of Rotation“ node in the AnimGraph. This example has two steering column bones, the main one connected to the steering wheel (pictured), and one lower down connecting to the steering rods. It is important that these nodes are placed after the Interior Handler node in the graph.

<img align="center" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/SteeringColumn_GroupedImage.png">
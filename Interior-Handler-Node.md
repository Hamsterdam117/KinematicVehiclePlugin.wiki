<img align="right" width="25%" src="/Hamsterdam117/KinematicVehiclePlugin/blob/main/GitHub-Wiki-Files/Images/InteriorHandler_Node.png">

The Interior Handler Node animates the interior controls of the vehicle: the steering wheel, pedals, handbrake and gear stick or paddle shifters. The handbrake is effectively treated as a pedal so has all the same config variables as the pedals. If pedals are hinged from above rather than the floor of the car, the rotation axis can contain a -1 to reverse the direction of rotation.

Each pedal has the following variables:
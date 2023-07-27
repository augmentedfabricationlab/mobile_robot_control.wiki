Urgent
* ~~Robot AB back_left wheel is turned 180 degrees and as a result is **immobile**~~

Relevant
* Robot cooperative control, how to include both robots within one ROS environment? (Relates to communication between the systems and collision-free planning)
* Robots cannot be placed in the same local network, as they have the same IP addresses.
* Placing the robots in a different network, removes the capability of controlling the UR10e's using direct control
* Robot AB experiences sudden shutoffs, and the robot BMS needs to be reset to be able to turn it back on. (same goes when the robot shuts off on low battery)
* Both robot AA and AB are still running the original vogui_packages, they still require updating with the newly received packages
* Emergency button press causes the robot to lose localization: _Check if the robot_odom topic keeps publishing when the button is pressed._
* Robot AA sometimes vibrates heavily from inside the platform when either moving the base or the manipulator.
* Robot AA lift does not operate over ROS

Desired
* Robot uses 3D LiDAR for 2D SLAM, should be capable of performing 3D SLAM with ideally higher accuracies.
* Planning base navigation trajectories, how to integrate?
* Planning manipulator actions with semi-constrained target poses (z-rotation free for example)

Questions:
* Actual payload of the mobile platform, how is the weight of the arm and lift accounted for? (Conflicting information online, 200kg/250kg/?)

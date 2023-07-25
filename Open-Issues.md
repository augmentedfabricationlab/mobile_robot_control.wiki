Urgent
* Robot AB back_left wheel is turned 180 degrees and as a result is **immobile**

Relevant
* Robots cannot be placed in the same local network, as they have the same IP addresses.
* Placing the robots in a different network, removes the capability of controlling the UR10e's using direct control
* In robot AB, the robot BMS needs to sometimes be reset before turning on.
* Both robot AA and AB are still running the original vogui_packages, they still require updating with the newly received packages
* Emergency button press causes the robot to lose localization: _Check if the robot_odom topic keeps publishing when the button is pressed._

Desired
* Robot uses 3D LiDAR for 2D SLAM, should be capable of performing 3D SLAM with ideally higher accuracies


Questions:
* Actual payload of the mobile platform, how is the weight of the arm and lift accounted for?

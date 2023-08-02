Final correct URDF creation (robot and docker):
1. Update universal_robot on mobile platform
2. Recreate URDF, verify rotations (arm, wheels, etc)
3. Check heights of all robot parts (return to step 2)
4. Add option in xacro for alternate wheel setup (return to step 2)
5. Recreate moveit packages
6. Create Docker image, and verify with grasshopper
7. ~Edit the urdf for local loading of the robot (paths to the mesh geometries)~
8. ~Verify local loading in grasshopper~
9. Create holy folder with final URDF/XACRO files.
10. ~If we stick to ROS convention, add the transformation for UR direct use.~ Not required anymore
11. Create docker compose files for AA and AB, both indoor and outdoor (4)

Grasshopper updates with corrected URDF:
1. ~Naming conventions should correspond to the MobileRobot class, especially in visualize robot block, and make it a ghcomponent not compas fab one.~
2. Remove local loading of the mobile robot
3. options to load from docker, robot (AA and AB), (from linux machine)
4. Check speed of the inverse_kinematics vs analytical
5. ~Argument wheel_type no longer relevant, the TF frames should be coming from the ROS~
6. Integrate necessary transformations for inverse_kinematics and planning into the MobileRobot class.
7. Document which transformations are necessary for which action. (for motion planing etc.) Make visualization.
8. ~Make transformations into methods like from_WCF_to_BCF(frame_WCF) from_BCF_to_WCF(frame_BCF) etc.~
9. Check all motion planning blocks.
10. Test setting the robot.RCF from tf tree.

* Check true lift translation by using ROS (measure)
* On mobile_robot class, if robot is loaded locally, define a fixed top_lift_frame from forward kinematics at initialization.
If robot is loaded from ROS, make a set_RCF_from_ROS() method, that can subscribe to the tf tree for robot_arm_base_link in robot_odom. Use this at initialization, and before any localization to update the RCF correctly.
 
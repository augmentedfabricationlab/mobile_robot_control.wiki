Final correct URDF creation:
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


* Check true lift translation by using ROS (measure)
* On mobile_robot class, if robot is loaded locally, define a fixed top_lift_frame from forward kinematics at initialization.
If robot is loaded from ROS, make a set_RCF_from_ROS() method, that can subscribe to the tf tree for robot_arm_base_link in robot_odom. Use this at initialization, and before any localization to update the RCF correctly.
 
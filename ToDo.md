Final correct URDF creation:
1. Update universal_robot on mobile platform
2. Recreate URDF, verify rotations (arm, wheels, etc)
3. Check heights of all robot parts (return to step 2)
4. Add option in xacro for alternate wheel setup (return to step 2)
5. Recreate moveit packages
6. Create Docker image, and verify with grasshopper
7. Edit the urdf for local loading of the robot (paths to the mesh geometries)
8. Verify local loading in grasshopper
9. Create holy folder with final URDF/XACRO files.
10. If we stick to ROS convention, add the transformation for UR direct use.
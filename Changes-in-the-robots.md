### In the AA:

* home/robot/catkin_ws/src/vogui_packages/manipulation/universal_robot/ur_e_description/urdf/ur10e.urdf.xacro
--> changed all "__kinematics" into "_kinematics"

* home/robot/catkin_ws/src/vogui_packages/robot/summit_xl_robot/summit_xl_bringup/launch/arm_complete.launch
--> under arm controllers, added the line
`<arg name="prefix" value=""/>` to avoid the prefix "robot_"

* Changed urdf "SHRXL-200102AB.urdf.xacro" to be in line with the "rbvogui_xl_lift_ur10e.urdf.xacro"

* home/catkin_ws/src/vogui_packages/robot_bringup/launch/bringup/description/rbvogui_xl_launch.xml
--> changed load_kinematics_file default from false to true

* updated ubuntu: \
`rosdep update` \
`sudo apt-get update` \
`sudo apt-get dist-upgrade` 

* installed moveit \
`sudo apt install ros-melodic-moveit`

* rebuilt the pcan driver following http://www.peak-system.com/fileadmin/media/linux/files/PCAN-Driver-Linux_UserMan_eng.pdf \
driver can be found in the downloads folder on the robot \
Binaries: Netdev \
Copied rules file from vogui_packages in the untarred folder \
Other references: \
https://forum.peak-system.com/viewtopic.php?t=1406 \
https://forum.peak-system.com/viewtopic.php?t=1180 \
https://github.com/RobotnikAutomation/barrett_hand/issues/13 \


* Wheels not transitioning from UnknownDeviceStatus to OpEnabled: \
stop the `screen -r bringup` (Ctrl-C) \
unplug the PEAK adapter (inside the robot front-right) \
restart the internal pc

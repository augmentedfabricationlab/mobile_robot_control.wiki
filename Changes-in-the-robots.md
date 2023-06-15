### In the AA:

* home/robot/catkin_ws/src/vogui_packages/manipulation/universal_robot/ur_e_description/urdf/ur10e.urdf.xacro
--> changed all "__kinematics" into "_kinematics"

* home/robot/catkin_ws/src/vogui_packages/robot/summit_xl_robot/summit_xl_bringup/launch/arm_complete.launch
--> under arm controllers, added the line
`<arg name="prefix" value=""/>` to avoid the prefix "robot_"

* home/catkin_ws/src/vogui_packages/robot_bringup/launch/bringup/description/rbvogui_xl_launch.xml
--> changed load_kinematics_file default from false to true
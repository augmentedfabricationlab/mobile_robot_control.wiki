`Running the Move-it and Gazebo GUIs`

	`cd ~/catkin_sim_ws`
	`source devel/setup.bash`

`Gazebo:`

	`roslaunch rbvogui_sim_bringup rbvogui_complete.launch robot_model:=rbvogui_xl robot_xacro:=rbvogui_xl_lift_ur10e.urdf.xacro launch_arm:=true arm_manufacturer:=ur arm_model:=lift_ur10e`

`Move-it with planner:`

	`ROS_NAMESPACE=robot roslaunch rbvogui_xl_lift_ur10e_moveit demo.launch`

`ROS navigation with arm:`

	`roslaunch rbvogui_sim_bringup rbvogui_complete.launch robot_model:=rbvogui_xl robot_xacro:=rbvogui_xl_lift_ur10e.urdf.xacro launch_arm:=true arm_manufacturer:=ur arm_model:=lift_ur10e run_localization:=true run_navigation:=true`

`ROS navigation without arm:`

	`roslaunch rbvogui_sim_bringup rbvogui_complete.launch robot_model:=rbvogui robot_xacro:=rbvogui_std.urdf.xacro run_localization:=true run_navigation:=true`

`Play with the arm using rqt_joint_trajectory:`

	`ROS_NAMESPACE=robot rosrun rqt_joint_trajectory_controller rqt_joint_trajectory_controller`

`Control the lift:`

	`rostopic pub /robot/lift_controller/command std_msgs/Float64 "data: 0.2"`
	

`ROS navigation with arm in CClab!`
        `roslaunch rbvogui_sim_bringup rbvogui_complete.launch robot_model:=rbvogui_xl robot_xacro:=rbvogui_xl_lift_ur10e.urdf.xacro launch_arm:=true arm_manufacturer:=ur arm_model:=lift_ur10e run_localization:=true run_navigation:=true world_package:=cclab_gazebo world:=worlds/cclab.world map_file:=cclab_map/cclab_map.yaml use_gpu:=false`
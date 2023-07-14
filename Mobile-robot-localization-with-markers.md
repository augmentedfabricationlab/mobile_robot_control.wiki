## Preparation

* Connect real sense camera to the Linux machine. Connect the Linux machine, Windows machine and the UR Robot to the hub.

## On the Linux machine

* If ros master is run on the Linux machine, make sure to launch the roscore, 

      roscore

  rosbridge,
	
      roslaunch rosbridge_server rosbridge_websocket.launch 

  and the tf2_web_republisher.
	
      rosrun tf2_web_republisher tf2_web_republisher

* Launch the robot. 

      cd ~/hand_eye_calibration
      source devel/setup.bash
      roslaunch ur_robot_driver ur10e_bringup.launch robot_ip:=192.168.0.210 kinematics_config:=/home/afabamc/hand_eye_calibration/my_robot_calibration.yaml

* Launch the calibrated results. 

      cd ~/hand_eye_calibration
      source devel/setup.bash
      conda deactivate && roslaunch easy_handeye publish_calib_ur10e.launch
	
* Launch the camera. 

      cd ~/hand_eye_calibration
      source devel/setup.bash
      roslaunch realsense2_camera rs_rgbd.launch
	
* Launch the aruco detector. (Change the marker size or dict if necessary)

      cd ~/hand_eye_calibration
      source devel/setup.bash
      roslaunch easy_aruco track_aruco_marker.launch camera_namespace:=/camera/color dictionary:=DICT_6X6_250  marker_size:=0.15 reference_frame:=camera_color_optical_frame camera_frame:=camera_color_optical_frame
	
* Open rviz. 

      cd ~/hand_eye_calibration
      source devel/setup.bash
      roslaunch ur_robot_driver example_rviz.launch 

* Get aruco pose related to robot base. 

      rosrun tf tf_echo /base /marker_0

## On Windows computer

* On the grasshopper environment, the tf frame can be fetched with the tf_client.
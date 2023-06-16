* On the **Linux computer,** to connect to robot Ros master:

    `export ROS_MASTER_URI=http://Hostname:11311`\
    `cd ~/catkin_ws`\
    `source devel/setup.bash`

* If cannot connect, add the IP address of the robot to /etc/hosts file on the computer, and add the IP address of the computer to /etc/hosts file on the robot by running the line below and editing the file.

    `sudo nano /etc/hosts`

* Back to the **mobile robot**, to see and resurrect the launch files on the robot:

    `screen -r bringup`\
    `ctrl + C` \
    `ent + R + ent`

* To launch the robot arm on the robot:

    `roslaunch summit_xl_bringup arm_complete.launch run_traj_control:=true`

* Launch the file servers and ros_bridge on the robot to be able to retrieve files from other computers:

    `roslaunch file_server file_server.launch`\
    `roslaunch rosbridge_server rosbridge_websocket.launch`

* On the Grasshopper file, you should be able to connect to the Ros master on the robot and load the robot model.
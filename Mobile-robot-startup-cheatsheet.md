# Start the robot:

* Turn the key. 

* Press the Restart button for couple seconds, the light will turn off.

* Wait until the lights are yellow/green, turn the robot arm on.

# On the Mobile Robot

## Necessary command lines:

* Launch the file servers and ros_bridge on the robot to be able to retrieve files from other computers:

* Launch the terminal on your laptop and exectute the following commands:

      ssh robotab@192.168.0.200
 
* Insert the password for the robot

      roslaunch file_server file_server.launch

* Launch for the moveit move_group (without the fake joint value publishers):

!!! Important: This command gives an error sometimes. If so, 

1. run the below demo.launch file, 

2. CTRL+C to cancel it, 

3. run the move_group.launch file again. 

(with the fake joint value publishers, do not run move_group and demo at the same time!)

      cd catkin_ws
      source devel/setup.bash
      roslaunch rbvogui_xl_ur20_liftkit_moveit_config demo.launch


CTRL+C

      cd catkin_ws
      source devel/setup.bash
      roslaunch rbvogui_xl_ur20_liftkit_moveit_config move_group.launch


## Visualisation:

      rviz

![Screenshot from 2025-04-14 10-51-02](https://github.com/user-attachments/assets/e1c0966a-8c6b-4dc7-9e14-d6aa7aff201b)

## Lift and joint states:

* Set the lift height:

      rostopic pub /robot/lift/lift_joint_position_controller/command std_msgs/Float64 "data: 0.0" 

* Check the lift height:

      rostopic echo /robot/lift/ewellix_driver/lift/pos

* Check the joint states:

      rostopic echo /joint_states

## Monitoring command lines:

* To see and resurrect the launch files on the robot:

      screen -r arm_bringup
      ctrl + C
      ent + R + ent

* To detach from screen:

      ctrl + A + D

* To boot everything:

      ./bringup.sh

----
* Launch for the robot driver, moveit etc.:

     ~/catkin_ws/src/vogui_packages/robot/rbvogui_common/moveit/rbvogui_xl_ur10e_liftkit_moveit_config/launch$ roslaunch rbvogui_xl_ur10e_liftkit_moveit_config rbvogui_xl_control.launch

~~* Launch the robot arm on the robot~~
~~roslaunch summit_xl_bringup arm_complete.launch run_traj_control:=true~~

* Launch the moveit configuration and control:

      roslaunch rbvogui_xl_ur10e_liftkit_moveit_config rbvogui_xl_control.launch
-----

# On the Windows computer

* On the Grasshopper file, you should be able to connect to the Ros master on the robot and load the robot model.

# On the Linux computer (in case you need for external tasks e.g. object perception)

* Connect to robot Ros master:

      export ROS_MASTER_URI=http://Hostname:11311
      cd ~/catkin_ws
      source devel/setup.bash

* If cannot connect, add the IP address of the robot to /etc/hosts file on the computer, and add the IP address of the computer to /etc/hosts file on the robot by running the line below and editing the file.

      sudo nano /etc/hosts
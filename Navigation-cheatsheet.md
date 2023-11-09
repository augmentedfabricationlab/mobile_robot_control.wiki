# Navigation basics

![overview_tf_small](https://github.com/augmentedfabricationlab/mobile_robot_control/assets/57141347/dd9f00fc-a5b8-4ed2-adc5-ac285ab22197)

Simplified:

<img width="760" alt="move_base_diagram" src="https://github.com/augmentedfabricationlab/mobile_robot_control/assets/57141347/aea9979b-7965-491c-886c-bbe688bcfdb5">

Watch these video series to understand basic navigation concepts better: https://www.youtube.com/watch?v=5nZc5iSr5is&ab_channel=TheConstruct

# SLAM Mapping & Localization

Open up the localization screen:

      screen -r localization

Start 'slam_gmapping' and 'amcl' for simultaneous localization and mapping.

To detach a screen press ctrl+A+D.

Open rviz:

      rviz

Make sure fixed frame is robot_map. 

Add the estimated poses by adding the topic PoseArray and set the topic /robot/particlecloud. This shows estimated poses. If you don't see them move the robot around.

Use "2D pose estimate" on the top bar to approximately place the robot where it is on the map. Once you move the robot, the estimation will get better and better and more concentrated.

![Screenshot from 2023-11-03 14-40-00](https://github.com/augmentedfabricationlab/mobile_robot_control/assets/57141347/afeabb63-826e-4e9d-b22a-011f5c3236a6)

# Path planning

Using '2D Nav Goal' on rviz, send the goal pose for the robot.

# Saving and using a map 

Once you have the desired map, execute the following command to save it (with a custom destination folder and the name of the map as follows):

      ROS_NAMESPACE=robot roslaunch summit_xl_localization map_saver.launch map_name:=my_map destination_folder:=/path/to/map/folder



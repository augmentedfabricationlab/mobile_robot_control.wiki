# Navigation basics

![overview_tf_small](https://github.com/augmentedfabricationlab/mobile_robot_control/assets/57141347/dd9f00fc-a5b8-4ed2-adc5-ac285ab22197)

Simplified:

<img width="760" alt="move_base_diagram" src="https://github.com/augmentedfabricationlab/mobile_robot_control/assets/57141347/aea9979b-7965-491c-886c-bbe688bcfdb5">

Watch these video series to understand basic navigation concepts better: https://www.youtube.com/watch?v=5nZc5iSr5is&ab_channel=TheConstruct

# Mapping

The RB-Vogui robot is able to map its environment thanks to the lasers it is equipped with.

Having the bringup launched, execute:

      ROS_NAMESPACE=robot roslaunch summit_xl_localization slam_gmapping.launch

Once you have the desired map, execute the following command to save it:

      ROS_NAMESPACE=robot roslaunch summit_xl_localization map_saver.launch

It will save your in the user home directory as map.yaml and map.png, but you can custom the
destination folder and the name of the map as follows:

      ROS_NAMESPACE=robot roslaunch summit_xl_localization map_saver.launch map_name:=my_map destination_folder:=/path/to/map/folder

# Localization

First of all you have to load the map you are going to work with. To do this, execute:

      ROS_NAMESPACE=robot roslaunch summit_xl_localization map_server.launch prefix:=robot

The available maps can be found in the summit_xl_localization package, in the maps folder. If
you want to change the map that is loaded:

      ROS_NAMESPACE=robot roslaunch summit_xl_localization map_server.launch prefix:=robot map_file:=file_to_load

Once you have the map loaded, you need to run the localization program

      ROS_NAMESPACE=robot roslaunch summit_xl_localization amcl.launch

Open rviz:

      rviz

Make sure fixed frame is robot_map. 

Add the estimated poses by adding the topic PoseArray and set the topic /robot/particlecloud. This shows estimated poses. If you don't see them move the robot around.

Use "2D pose estimate" on the top bar to approximately place the robot where it is on the map. Once you move the robot, the estimation will get better and better and more concentrated.

![Screenshot from 2023-11-03 14-40-00](https://github.com/augmentedfabricationlab/mobile_robot_control/assets/57141347/afeabb63-826e-4e9d-b22a-011f5c3236a6)

# Path planning




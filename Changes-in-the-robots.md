# AB New vogui_packages implementation
* following the steps as provided in communication 

### Faults
* Wheels flicker between READY_TO_SWITCH_ON SWITCH_ON_DISABLED, and set_sync_parameters \
robotnik_base_hw: the hardware is not ready \
ConfigurePDO]: MotorDriveI-3::ConfigurePDO:1800: Destroying PDO -> [22 0 18 1 | 83 1 0 80] \
MotorDriveI-4::SwitchToStatus: Node 4: Drive status changed from READY_TO_SWITCH_ON to SWITCH_ON_DISABLED \

* Error in ./bringup.rh RTKLIB not installed in /opt/RTKLIB
* /charge_manager: Trying to set the output a higher freq than allowed
* rosdep install --from-paths src --ignore-src -r -y \
astra_camera: Cannot locate rosdep definition for [libuvc]
* new packages of "roboteq_bms", "robotnik_signal_manager", and "rosserial" throw errors. \
cannot find node "roboteq_bms.py", leds_driver_node.py", and "serial_node.py" \
FIX?: replacing the package by the original version
* ~in "screen -r bringup" leds_node is red, thus not running~
* changed in robot_leds.py: \
cmd_vel_topic_name = rospy.get_param(self.node_name + "/cmd_vel") \
to \
cmd_vel_topic_name = rospy.get_param("~cmd_vel_topic", "robotnik_base_control/cmd_vel")

https://askubuntu.com/questions/1183098/dock-disappeared-after-upgrade-to-ubuntu-19-10-only-visible-in-activities-overv

# In the AA & AB:

* home/robot/catkin_ws/src/vogui_packages/manipulation/universal_robot/ur_e_description/urdf/ur10e.urdf.xacro
--> changed all "__kinematics" into "_kinematics"

* home/robot/catkin_ws/src/vogui_packages/robot/summit_xl_robot/summit_xl_bringup/launch/arm_complete.launch --> under arm controllers, added the line
`<arg name="prefix" value=""/>` to avoid the prefix "robot_"

* Changed urdf "SHRXL-200102AB.urdf.xacro" (/home/robot/catkin_ws/src/vogui_packages/robot/rbvogui_common/rbvogui_description/robots) to be in line with the "rbvogui_xl_lift_ur10e.urdf.xacro" \
Replaced the folders from newly received package: \
rbvogui_description \
robotnik_sensors

* Also changed the ewellix height from 0.73 to 0.62 in ewellix_lift_700mm.urdf and ewellix_lift_700mm.urdf.xacro at /home/robot/catkin_ws/src/vogui_packages/others/ewellix_description/urdf. \
And the mesh position in ewellix_lift_700mm.urdf: "robot_ewellix_lift_base_link"> from xyz="0 0 0" to xyz="0 0 -0.11"

* IMPORTANT ABOUT ROBOT ARM BASE ORIENTATION:

> * Both the "SHRXL-200102AB.urdf.xacro" and "SHRXL-200102AB.urdf" (used in moveit config) have the below orientation for the arm base joint.

        <joint name="${prefix}arm_base_joint" type="fixed">
            <origin xyz="0 0 0.015" rpy="0 0 -0.785398"/>
            <parent link="${prefix}ewellix_lift_top_link" />
            <child link="${prefix}arm_base_link" />
        </joint>

> * While the "rbvogui_xl_lift_ur10e_indoor.urdf" and "rbvogui_xl_lift_ur10e.urdf" have it like below.

        <joint name="${prefix}arm_base_joint" type="fixed">
            <origin xyz="0 0 0.015" rpy="0 0 2.35619449019"/>
            <parent link="${prefix}ewellix_lift_top_link" />
            <child link="${prefix}arm_base_link" />
        </joint>

> * This means that base and base link are oriented in ROS to other side. You should be able to use ROS loaded robot to use for move-it planning and control the robot in joint space. However it WON'T work in cartesian space, will be 180 degrees rotated. \
todo: We can have a walk around of this by setting the robot.RCF statically instead of loading from model, but this requires first discussion.

> * If you load locally, you can control the robot in cartesian space and the joint space. Also be able use the move-it planning.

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
copy rules file from catkin_ws to the peak driver folder before building \
build and install the peak-driver

* Setup RT kernel: \
`sudo apt install build-essential git libssl-dev libelf-dev` \
`sudo apt install flex bison` \
https://cdn.kernel.org/pub/linux/kernel/projects/rt/5.4/ \
`wget https://cdn.kernel.org/pub/linux/kernel/projects/rt/5.4/patch-5.4.242-rt81.patch.xz` \
`wget https://cdn.kernel.org/pub/linux/kernel/projects/rt/5.4/patch-5.4.242-rt81.patch.sign` \
https://cdn.kernel.org/pub/linux/kernel/v5.x/ \
`wget https://cdn.kernel.org/pub/linux/kernel/v5.x/linux-5.4.242.tar.xz` \
`wget https://cdn.kernel.org/pub/linux/kernel/v5.x/linux-5.4.242.tar.sign` \
Unpacking \
`xz -cd linux-5.4.242.tar.xz | tar xvf -` \
`cd linux-5.4.242` \
Apply patch \
`xzcat ../patch-5.4.242-rt81.patch.xz | patch -p1` \
Set config \
`cp -v /boot/config-$(uname -r) .config` \
`make olddefconfig` \
`make menuconfig` \
Change PREEMPTION_MODEL to "Fully Preemptible Kernel" \
`scripts/config --disable SYSTEM_TRUSTED_KEYS --disable SYSTEM_REVOCATION_KEYS --disable CONFIG_DEBUG_INFO_BTF`
Make package \
`make deb-pkg -j $(nproc)` \

References: \
https://chenna.me/blog/2020/02/23/how-to-setup-preempt-rt-on-ubuntu-18-04/
https://github.com/frankaemika/libfranka/issues/62
https://stackoverflow.com/questions/51669724/install-rt-linux-patch-for-ubuntu
https://www.peak-system.com/fileadmin/media/linux/index.htm
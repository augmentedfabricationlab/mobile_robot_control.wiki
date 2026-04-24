P.S. Based on the Robotnik instructions from the manual.

# General Commands

## To connect from other stations

```bash
ros2 launch rosbridge_server rosbridge_websocket_launch.xml
```

## To load the robot model from other stations: (wip)

Run the file server:

```bash
source ~/other_ws/install/setup.bash
ros2 run file_server2 file_server2_node
```

Run a moveit launch:

```bash
ros2 launch shrxl-200102aa_moveit_config move_group.launch.py 
```
# Motion planning and execution via Moveit

Start the UR arm using the Teach Pendant. Make sure that remote control is enabled. Make sure the External Control is loaded as a program. Then, execute the program from ROS using the following service.

```bash
ros2 service call /robot/arm/dashboard_client/play std_srvs/srv/Trigger {}
```

Make sure that the program is running. Make sure that joint_trajectory_controller is active.


```bash
ros2 control list_controllers --ros-args -r __ns:=/robot/arm
```

If not, active it:


```bash
ros2 control switch_controllers --activate joint_trajectory_controller --ros-args -r __ns:=/robot/arm
```

Run MoveIt to control the arm from ROS 2.

For SHRXL-200102AA:


```bash
ros2 launch robot_bringup robot_moveit.launch.py moveit_package:=shrxl-200102aa_moveit_config
```

For SHRXL-200102AB:


```bash
ros2 launch robot_bringup robot_moveit.launch.py moveit_package:=shrxl-200102ab_moveit_config
```

# Using the Move Motion Primitive of the Mobile Base

- Use 1 axis at a time: either x, y or theta - not combined. This creates an issue for motions being mixed up and robot behaves unexpectedly.
- Max velocity is at default around 0.8. If you put in all 0 values in max velocities it takes the default value. 0.1 is very slow, unexpectedly 0.08 is fast again. Check this.
- To cancel an action use the below command not CTRL-C. Also dead man button of the pad stops temporarily.

---

## Send Goal

```bash
ros2 action send_goal /robot/move robotnik_navigation_msgs/action/Move "goal:
  x: 0.1
  y: 0.0
  theta: 0.0  
maximum_velocity:
  linear:
    x: 0.0
    y: 0.0
    z: 0.0
  angular:
    x: 0.0
    y: 0.0
    z: 0.0"
```

## Response of Send Goal

`Waiting for an action server to become available...`
`Sending goal:`
     `goal:`
  `x: 0.1`
  `y: 0.0`
  `theta: 0.0`
`maximum_velocity:`
  `linear:`
    `x: 0.0`
    `y: 0.0`
    `z: 0.0`
  `angular:`
    `x: 0.0`
    `y: 0.0`
    `z: 0.0`

`Goal accepted with ID: ea9668fe1db6414ab1455a404d79cd83`

`Result:`
    `response:`
  `success: true`
  `message: Goal succeeded`

`Goal finished with status: SUCCEEDED`

## Cancel Goal

```bash
ros2 service call /robot/move/_action/cancel_goal action_msgs/srv/CancelGoal "{goal_info: {goal_id: {uuid: [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]}, stamp: {sec: 0, nanosec: 0}}}"
```

## Response of Cancel

`waiting for service to become available...`
`requester: making request: action_msgs.srv.CancelGoal_Request(goal_info=action_msgs.msg.GoalInfo(goal_id=unique_identifier_msgs.msg.UUID(uuid=array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], dtype=uint8)), stamp=builtin_interfaces.msg.Time(sec=0, nanosec=0)))`

`response:`
`action_msgs.srv.CancelGoal_Response(return_code=0, goals_canceling=[action_msgs.msg.GoalInfo(goal_id=unique_identifier_msgs.msg.UUID(uuid=array([199,  73,  74, 225, 130, 173,  64, 217, 183, 201,  52, 110, 170,`
       `177,  63, 230], dtype=uint8)), stamp=builtin_interfaces.msg.Time(sec=1776429026, nanosec=567745944))])`

## Check the Goal Status

```bash
ros2 topic echo /robot/move/_action/status
```

## Goal Status

Code | Name | Meaning
-- | -- | --
0 | UNKNOWN | Should not normally appear
1 | ACCEPTED | Goal accepted but not yet executing
2 | EXECUTING | Goal is currently running
3 | CANCELING | Cancel requested, stopping
4 | SUCCEEDED | Goal finished successfully
5 | CANCELED | Goal was canceled
6 | ABORTED | Goal failed
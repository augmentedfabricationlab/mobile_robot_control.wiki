Problem: The pins on the charger connector and the robot connector have burnt. The battery fuse (F1 - 25A beige fuse on it) was burnt. Also rostopic /robot/battery_estimator/data returned nothing. The robot was not charging.

Solution: Connected the manual charger 4 red cables (positive) to F1, and 4 black (negative) to port 2 directly. Changed the fuse. The robot is now charging. 

The docking station with plates can be used to charge as well but, both batteries SHOULD NOT be connected at the same time.

The robot_params/common/battery_params.env had wrong BMS model (roboteq), corrected to daly. Now the rostopic publishes the values.

Next: The connector modules will be purchased and resoldered to make charging from docker feasible again.
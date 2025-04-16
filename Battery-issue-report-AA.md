Problem: The pins on the charger connector and the robot connector have burnt. The battery fuse (F1 - 25A beige fuse on it) was burnt. Also rostopic /robot/battery_estimator/data returned nothing. The robot was not charging.

Solution: Connected the manual charger 4 red cables (positive) to F1, and 4 black (negative) to port 2 directly. Changed the fuse. The robot is now charging. 
Note: We took the 25A fuse from F14 (UR fuse) and put a 20 there cause there were no other 25A. (robotnik confirmed) This should be changed back to 25A.

The docking station with plates can be used to charge as well but, both batteries SHOULD NOT be connected at the same time.

The robot_params/common/battery_params.env had wrong BMS model (roboteq), corrected to daly. Now the rostopic publishes the values.

Next: The connector modules will be purchased and resoldered to make charging from docker feasible again.

![IMG_9649](https://github.com/user-attachments/assets/af0be817-16e5-43e2-86e5-f17ed934ed1f)
![IMG_9648](https://github.com/user-attachments/assets/2ce7488d-90f0-482c-9d10-42ade8e5e8cb)
![IMG_9651](https://github.com/user-attachments/assets/d316b784-7cf6-4c66-af83-eb7b935ad802)
![BMS](https://github.com/user-attachments/assets/26a5c70e-ef4c-408b-bf57-544dedc0cd84)
![IMG_9674](https://github.com/user-attachments/assets/38e09b5c-83fb-41cb-a36d-7c3798fe19e1)
![IMG_9672 (1)](https://github.com/user-attachments/assets/07304f5e-7675-425f-840e-0db3c93ddd23)

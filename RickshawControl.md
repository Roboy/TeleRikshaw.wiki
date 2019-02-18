# 3. Setup for Rickshaw control  
![Rickshaw control architecture](https://github.com/Roboy/TeleRikshaw/wiki/img/RickshawControl.png)  
As depicted above, Unity publishes to the following topics via [ROS#](https://github.com/siemens/ros-sharp):  

| topic | type | 
| ----- | ---- |
| cmd_vel  | geometry_msgs/Twist  |

Unity also subscribes to the following topics via [ROS#](https://github.com/siemens/ros-sharp):  

| topic | type | 
| ----- | ---- |
| speed | std_msgs/String  |
| battery | std_msgs/String  |

On the Rickshaw a ROS node processes these topics, so that the Rickshaw behaves accordingly.

---

The following tutorials describe how to setup Unity and the ROS environment on the Rickshaw to achieve this setting for Rickshaw control:  
* [3.1 Step-by-step instructions](https://github.com/Roboy/TeleRikshaw/wiki/RickshawControl_StepByStep)  
* [3.2 Docker instructions](https://github.com/Roboy/TeleRikshaw/wiki/RickshawControl_Docker)  
* [3.3 Unity setup](https://github.com/Roboy/TeleRikshaw/wiki/RickshawControl_Unity)
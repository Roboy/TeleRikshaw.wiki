# 1. Setup for RC car control  
![RC car control architecture](https://github.com/Roboy/TeleRikshaw/wiki/img/RCCarControl.png)  
As depicted above, Unity publishes to the following topics via [ROS#](https://github.com/siemens/ros-sharp):  

| topic | type | 
| ----- | ---- |
| `direction_car`  | std_msgs/String  |
| `speed_car`  | std_msgs/String  |
| `music`  | std_msgs/String  |

Unity also subscribes to the following topics via [ROS#](https://github.com/siemens/ros-sharp):  

| topic | type | 
| ----- | ---- |
| `speed` | std_msgs/String  |

On the RaspberryPi some ROS nodes process these topics and read/write to/from the serial port of the Arduino using [rosserial_arduino](wiki.ros.org/rosserial_arduino) and [rosserial_python](http://wiki.ros.org/rosserial_python) , so that the RC car behaves accordingly.  

---

The following tutorials describe how to setup the RaspberryPi and Unity to achieve this setting for RC car control:  
* [1.1 Step-by-step instructions](https://github.com/Roboy/TeleRikshaw/wiki/RCControl_StepByStep)  
* [1.2 Docker instructions](https://github.com/Roboy/TeleRikshaw/wiki/RCControl_Docker)
* [1.3 Unity setup](https://github.com/Roboy/TeleRikshaw/wiki/RCControl_Unity)
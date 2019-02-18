# 1.3 Unity setup
**Prerequisites**  
* Unity 2018.3
* Tutorial [1.1](https://github.com/Roboy/TeleRikshaw/wiki/RCControl_StepByStep) or [1.2](https://github.com/Roboy/TeleRikshaw/wiki/RCControl_Docker)

**Installation**  
* Get the TeleRickshaw repository:
```
$ git clone https://github.com/Roboy/TeleRikshaw
$ git checkout devel
```
* Open the TeleRickshaw [Unity project](https://github.com/Roboy/TeleRikshaw/tree/devel/Unity)
* Select the GameObject `HandleBar` in the Hierarchy window
* Change the `Ros Bridge Server Url` of the script `Ros Connector` in the Inspector window to:
```
ws://YOUR_RASPBERRYPI_IP:9090
```

**Run**  
* Press the Play Button

**Test with ROS**  
* The terminal where you launched `unity_communication.launch` will show that a client is connected
* Unity publishes to the following topics:  
| topic | type | description |  
| ----- | ---- | ----------- |
| direction_car  | std_msgs/String  |  |
| speed_car  | std_msgs/String  |  |
| music  | std_msgs/String  |  |
* Unity subscribes to the following topics:
| topic | type | description |  
| ----- | ---- | ----------- |
| speed | std_msgs/String  |  |
| battery  | std_msgsString  |  |
| cmd_vel  | geometry_msgs/Twist  |  |


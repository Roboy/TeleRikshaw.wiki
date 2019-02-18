# 1.3 Unity setup
**Prerequisites**  
* Unity 2018.3
* Tutorial [3.1](https://github.com/Roboy/TeleRikshaw/wiki/RickshawControl_StepByStep) or [3.2](https://github.com/Roboy/TeleRikshaw/wiki/RickshawControl_Docker)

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
ws://RICKSHAW_IP:9090
```

**Run**  
* Press the Play Button

**Test with ROS**  
* The terminal where you launched `unity_communication.launch` will show that a client is connected
* Unity publishes to the following Rickshaw topics:  

| topic | type | 
| ----- | ---- |
| `cmd_vel`  | geometry_msgs/Twist  |

* Unity subscribes to the following Rickshaw topics:

| topic | type | 
| ----- | ---- |
| `speed` | std_msgs/String  |
| `battery` | std_msgs/String  |

* You can easily check it in a new terminal on the Rickshaw computer by:
```
$ rostopic list
```


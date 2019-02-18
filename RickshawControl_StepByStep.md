# 3.1 Step-by-step instructions  
**Prerequisites**
* Ubuntu 16.04
* ROS kinetic with `catkin_ws`

**Installation**
* Install the required ROS packages:
```
$ sudo apt-get install ros-kinetic-rosbridge-server
```
* Get the TeleRickshaw repository
```
$ git clone https://github.com/Roboy/TeleRikshaw
$ git checkout devel
```
* Move the ROS files to your `catkin_ws`:
```
$ mv TeleRickshaw/RaspberryPi/src ~/catkin_ws/src/
```
* Source your `catkin_ws`:
```
$ source ~/catkin_ws/devel/setup.bash
```
* Make the ROS node executable:
```
$ cd ~/catkin_ws/src/rickshaw_control/src
$ chmod +x speed_handler.py
```
* Note your IP address for the upcoming [Unity setup](https://github.com/Roboy/TeleRikshaw/wiki/RickshawControl_Unity):
```
$ ifconfig
```

**Run**
* Establish the communication with Unity:
```
$ roslaunch file_server unity_communication.launch
```
* Launch the control ROS node:
```
$ rosrun rickshaw_control speed_handler
```
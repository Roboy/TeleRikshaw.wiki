# 1.1 Step-by-step instructions  
**Prerequisites**  
* Ubuntu MATE 16.04 on RaspberryPi 3B+

**Installation**  
* [Install ROS kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu)
* [Setup your `catkin_ws`](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment)
* Install the required ROS packages:  
```
$ sudo apt-get install ros-kinetic-rosbridge-server ros-kinetic-rosserial-arduino ros-kinetic-rosserial
```
* Get the TeleRickshaw repository:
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
* Note your IP address for the upcoming [Unity setup](https://github.com/Roboy/TeleRikshaw/wiki/RCControl_Unity):
```
$ ifconfig
```

**Run**
* Establish the communication with Unity:
```
$ roslaunch file_server unity_communication.launch
```
* Launch the control nodes:
```
$ roslaunch stan_control subscribers.launch
```
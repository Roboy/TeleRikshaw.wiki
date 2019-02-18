# 2.2 Setup video streaming with ROS  
**Prerequisites**  
* Ubuntu MATE 16.04 on RaspberryPi 3B+
* ROS kinetic with a setup `catkin_ws`
* connected RaspberryPi camera

**Installation**  
* Enable and setup RaspberryPi camera:
```
$ sudo rpi-update
$ sudo raspi-config # select Interface Options and enable camera
```
* Reboot RaspberryPi
* Install [`raspicam_node`](https://github.com/UbiquityRobotics/raspicam_node):
```
$ sudo sh -c 'echo "deb https://packages.ubiquityrobotics.com/ubuntu/ubiquity xenial main" > /etc/apt/sources.list.d/ubiquity-latest.list'
$ sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key C3032ED8
$ sudo apt-get update
$ sudo apt install ros-kinetic-raspicam-node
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
* Note your IP address for the upcoming [Unity setup](https://github.com/Roboy/TeleRikshaw/wiki/RaspiVideo_ROS_Unity):
```
$ ifconfig
```

**Run**
* Establish the communication with Unity:
```
$ roslaunch file_server unity_communication.launch
```
* make sure the camera is not used by any process
* launch raspicam_node and republish video stream as [sensor_msgs/CompressedImage](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/CompressedImage.html):
```
$ roslaunch stan_control raspicam.launch
```
* Start video capturing:
```
$ rosservice call /raspicam_node/start_capture
```
* Optional: Directly test the video stream with:
```
$ rosrun image_view image_view image:=/raspicam_node/image_raw
```

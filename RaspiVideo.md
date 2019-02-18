# 2. Setup for video streaming  
In general, there are two possibilities for live video streaming from a RaspberryPi camera to Unity. These two possibilities are described in the following.  
![RPiCamWebInterface architecture](https://github.com/Roboy/TeleRikshaw/wiki/img/RPiCamWebInterface.png)  
In the setting above, the [RPiCamWebInterface](https://elinux.org/RPi-Cam-Web-Interface) publishes the RaspberryPi camera video to an Apache HTTP Server. Unity accesses this Web data and displays the stream.

![ROS video streaming architecture](https://github.com/Roboy/TeleRikshaw/wiki/img/ROSVideo.png) 
As depicted above, Unity subscribes to the following topics via [ROS#](https://github.com/siemens/ros-sharp):  

| topic | type | 
| ----- | ---- |
| `image/compressed`  | sensor_msgs/CompressedImage  |

On the RaspberryPi the ROS node [`raspicam_node`](https://github.com/UbiquityRobotics/raspicam_node) wraps the video stream from the RaspberryPi camera into a ROS topic of type [sensor_msgs/Image](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Image.html). Another node converts this topic to the type [sensor_msgs/CompressedImage](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/CompressedImage.html) to reduce the data load.

---

The following tutorials describe how to setup the RaspberryPi and Unity to achieve these settings for RaspberryPi video streaming:  
* [2.1 Setup video streaming with RPiCamWebInterface](https://github.com/Roboy/TeleRikshaw/wiki/RaspiVideo_RPiCamWebInterface)  
  * [2.1.1 Unity setup](https://github.com/Roboy/TeleRikshaw/wiki/RaspiVideo_RPiCamWebInterface_Unity)  
* [2.2 Setup video streaming with ROS](https://github.com/Roboy/TeleRikshaw/wiki/RaspiVideo_ROS)  
  * [2.2.1 Unity setup](https://github.com/Roboy/TeleRikshaw/wiki/RaspiVideo_ROS_Unity)  

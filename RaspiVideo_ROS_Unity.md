# 2.2.1 Unity setup
**Prerequisites**  
* Unity 2018.3
* Tutorial [2.2](https://github.com/Roboy/TeleRikshaw/wiki/RaspiVideo_ROS)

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
* Select the GameObject `ScreenDisplay` in the Hierarchy window
* Delete the Script `Stream Video`
* Add the Script [`Image Subscriber`](https://github.com/Roboy/TeleRikshaw/blob/devel/Unity/Assets/RosSharp/Scripts/RosBridgeClient/RosCommuncation/ImageSubscriber.cs) to the GameObject `ScreenDisplay`
* Change the `Topic` of the Script `Image Subscriber` to:
```
/raspicam_node/image_repub/compressed
```
* Drag the GameObject `ScreenDisplay` into the `Mesh Renderer` of the Script `Image Subscriber`  

**Run**  
* Press the Play Button

**Test with ROS**  
* The terminal where you launched `unity_communication.launch` will show that a client is connected
* Unity subscribes to the following video topic:  

| topic | type | 
| ----- | ---- |
| `raspicam_node/image_repub/compressed`  | sensor_msgs/CompressedImage  |

* You can easily check it in a new terminal on your RaspberryPi by:
```
$ rostopic list
```

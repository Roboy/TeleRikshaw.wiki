# 2.1.1 Unity setup
**Prerequisites**  
* Unity 2018.3
* Tutorial [2.1](https://github.com/Roboy/TeleRikshaw/wiki/RaspiVideo_RPiCamWebInterface)

**Installation**  
* Get the TeleRickshaw repository:
```
$ git clone https://github.com/Roboy/TeleRikshaw
$ git checkout devel
```
* Open the TeleRickshaw [Unity project](https://github.com/Roboy/TeleRikshaw/tree/devel/Unity)
* Select the GameObject `ScreenDisplay` in the Hierarchy window
* Change the `M Url` of the script `Stream Video` in the Inspector window to:
```
http://YOUR_RASPBERRYPI_IP/html/cam_pic.php
```

**Run**  
* Press the Play Button


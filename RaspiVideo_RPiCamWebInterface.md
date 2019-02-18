# 2.1 Setup video streaming with [RPiCamWebInterface]([RPiCamWebInterface](https://elinux.org/RPi-Cam-Web-Interface))   
**Prerequisites**
* Ubuntu MATE on RaspberryPi 3B+
* connected RaspberryPi camera

**Installation**
* Enable and setup RaspberryPi camera:
```
$ sudo rpi-update
$ sudo raspi-config # select Interface Options and enable camera
```
* Reboot RaspberryPi
* Setup [RPi Cam Web Interface](https://elinux.org/RPi-Cam-Web-Interface):
```
$ sudo apt-get update
$ sudo apt-get dist-upgrade
$ git clone https://github.com/silvanmelchior/RPi_Cam_Web_Interface.git
$ cd RPi_Cam_Web_Interface
$ ./install.sh
```
* Note your IP address for the upcoming [Unity setup](https://github.com/Roboy/TeleRikshaw/wiki/RaspiVideo_RPiCamWebInterface_Unity):
```
$ ifconfig
```

**Run**
* make sure the camera is not used by any process
* start camera software:
```
$ ./start.sh
```
* open your Browser and insert the following address to directly check your video stream:
```
http://YOUR_RASPBERRYPI_IP/html/cam_pic.php
```
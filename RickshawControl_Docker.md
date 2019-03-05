# 3.2 Docker instructions  
**Prerequisites**  
* Ubuntu

**Installation**  

* Get the TeleRickshaw repository:
```
$ git clone https://github.com/Roboy/TeleRikshaw
$ git checkout devel
```
* Build the Docker images:
```
$ cd ~/TeleRikshaw/RaspberryPi/Docker
$ sudo docker build -t roboy_tr_rickshaw -f Rickshaw_control .
$ sudo docker build -t roboy_tr_unity -f Unity_communication .
```

**Run**  
* Run the Docker container as `roboy_tr_rickshaw`:
```
$ sudo docker run -it --name roboy_tr_rickshaw roboy_tr_rickshaw
```
* Launch the processing node in the container shell:
```
> rosrun rickshaw_control speed_handler.py
```
* Run the Docker container as `roboy_tr_unity` and forward the rosbridge port:
```
$ sudo docker run -it -p 192.168.1.32:9090:9090 --name roboy_tr_unity roboy_tr_unity
```
* Establish the communication with Unity in the container shell:
```
> roslaunch file_server unity_communication.launch
```

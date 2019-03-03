# 1.2 Docker instructions  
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
$ cd ~/TeleRikshaw/Docker
$ sudo docker build -t roboy_tr_rc -f RC_car_control .
$ sudo docker build -t roboy_tr_unity -f Unity_communication .
```

**Run**  
* Run the Docker container as `roboy_tr_rc` and give access to the serial port:
```
$ sudo docker run -it --device=/dev/ttyACM0 --name roboy_tr_rc roboy_tr_rc
```
* Launch the control nodes in the container shell:
```
> roslaunch stan_control subscribers.launch
```
* Run the Docker container as `roboy_tr_unity` to establish the communication with Unity and forward the rosbridge port:
```
$ sudo docker run -it -p 192.168.1.32:9090:9090 --name roboy_tr_unity roboy_tr_unity
```
* Establish the communication with Unity in the container shell:
```
> roslaunch file_server unity_communication.launch
```

# 1.2 Docker instructions  
**Prerequisites**  
* Ubuntu

**Installation**  

* Get the TeleRickshaw repository:
```
$ git clone https://github.com/Roboy/TeleRikshaw
$ git checkout devel
```
* Build the Docker image:
```
$ cd ~/TeleRikshaw/Docker
$ sudo docker build -t roboy_tr -f RC_car_control .
```

**Run**  
* Run the Docker container as `roboy_tr_rc_server` and forward the rosbridge port:
```
$ sudo docker run -it -d -p 192.168.1.32:9090:9090 --name roboy_tr_rc_server roboy_tr
```
* Enter the container shell:
```
$ docker exec -it roboy_tr_rc_server bash
```
* Establish the communication with Unity in the container shell:
```
> roslaunch file_server unity_communication.launch
```
* Enter a new container shell:
```
$ docker exec -it roboy_tr_rc_server bash
```
* Launch the control nodes in the new container shell:
```
> roslaunch stan_control subscribers.launch
```
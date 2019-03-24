# 3.2 Docker instructions  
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
$ cd ~/TeleRikshaw/RaspberryPi/Docker
$ sudo docker build -t roboy_tr -f TeleRickshaw_complete .
```

**Run**  
* Run the Docker container as `roboy_tr` and setup the network connection between host and Docker container:
```
$ sudo docker run -it -d --network=host --name roboy_tr roboy_tr:latest bash
```
* Enter a Docker container shell:
```
$ sudo docker exec -it roboy_tr bash
```
* Set the environment variables in the container shell:
```
> export ROS_MASTER_URI=<HOST_IP>:11311/
> export ROS_IP=<HOST_IP>
```
* Establish the communication to Unity in the container shell:
```
> roslaunch file_server unity_communication.launch
```
* Enter a new Docker container shell:
```
$ sudo docker exec -it roboy_tr bash
```
* Set the environment variables in the container shell:
```
> export ROS_MASTER_URI=<HOST_IP>:11311/
> export ROS_IP=<HOST_IP>
```
* Run the speed node in the Docker container shell:
```
> rosrun rickshaw_control speed_handler.py
```
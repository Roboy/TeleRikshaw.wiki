# How to configure the environment to use the Docker image with ROS  

There is one Docker image for each task: [RC_car_control](https://github.com/Roboy/TeleRikshaw/blob/devel/Docker/RC_car_control), [Rickshaw_control](https://github.com/Roboy/TeleRikshaw/blob/devel/Docker/Rickshaw_control) and [Unity_communication](https://github.com/Roboy/TeleRikshaw/blob/devel/Docker/Unity_communication). However, it appears to be handy (and saves space) to have one Docker image, that accomplishes all tasks: [TeleRickshaw_complete](https://github.com/Roboy/TeleRikshaw/blob/devel/Docker/TeleRickshaw_complete)   
This tutorial shows how to configure the environment to use this Docker image with ROS.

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
$ sudo docker build -t roboy_tr -f TeleRickshaw_complete .
```  

**Run**  
* Check the IP address of your host:
```
$ ifconfig
```
* Run the Docker container as `roboy_tr`, forward the rosbridge port and forward the ROS master port:
```
$ sudo docker run -it -p <IPAddressOfHost>:9090:9090 -p 11111:11311 --name roboy_tr roboy_tr
```
* Set the network environment variables in the container shell:
```
> export ROS_MASTER_URI=http://0.0.0.0:11111
```
* Launch the ROS master in the container shell:
```
> roscore
```
**Access roscore in container**
* Open a new container shell:
```
$ sudo docker exec -it roboy_tr bash
```
* Check the IP address of your Docker container in the container shell:
```
> ifconfig
```
* Set the network environment variables in the container shell:
```
> export ROS_IP=<IPAddressOfDockerContainer>
```
* Check your connection with ROS in the container shell:
```
> rostopic list
```
**Access roscore outside the container**
* Check the IP address of your host:
```
$ ifconfig
```
* Set the network environment variables:
```
$ export ROS_MASTER_URI=http://0.0.0.0:11111
$ export ROS_IP=<IPAddressOfHost>
```
* Check your connection with ROS:
```
$ rostopic list
```
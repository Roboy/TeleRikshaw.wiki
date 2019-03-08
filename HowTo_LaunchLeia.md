# How to launch the TeleRickshaw nodes on Leia   

* Access Leia via ssh   
  * IP address: `192.168.0.116`  
  * password: `Roboy2016`

* Run the Docker container:
```
$ sudo docker run -it -d --network=host --name roboy_tr roboy_tr:latest bash
```
* Enter a Docker container shell:
```
$ sudo docker exec -it roboy_tr bash
```
* Set the environment variables in the container shell:
```
> export ROS_MASTER_URI=http://192.168.0.116:11311/
> export ROS_IP=192.168.0.116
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
> export ROS_MASTER_URI=http://192.168.0.116:11311/
> export ROS_IP=192.168.0.116
```
* Run the speed node in the Docker container shell:
```
> rosrun rickshaw_control speed_handler.py
```
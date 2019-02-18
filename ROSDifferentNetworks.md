# Setup for ROS across different networks

The described settings easily work if all ROS nodes are in the same network. However, the Rickshaw and RC car should be mobile and move far away from the VR station as well, which requires the Rickshaw and RC car to be in a different network, for instance LTE.

To achieve this, [husarnet](https://husarion.com/) is used. It is a P2P VPN network dedicated for robots, autonomous vehicles and industrial IoT applications and allows to connect devices without any central cloud forwarding traffic. 

* Install [husarnet](https://husarion.com/) on each device:
```
curl https://install.husarnet.com/install.sh | sudo bash
```
* Register and login to the [Husarnet Dashboard](https://app.husarnet.com/)
* Add a new network in the Web GUI:
```
Create Network
```
* On each device setup the network environment by pasting the following in the `bashrc`:
```
export ROS_MASTER_URI=http://master:11311
export ROS_IPV6=on
export ROS_HOSTNAME=<same_name_as_device_name_in_Web_GUI>
```
* Setup husarnet for each device by:
```
$ sudo husarnet websetup
```
* You will get a response similiar to:
```
Go to https://app.husarnet.com/husarnet/fc94cd22622bf708b9bb22d5589275fa8832943ffdb0175bff7e16ce to manage your network from web browser.
```
* Click on that link and register each device in the Web GUI (choose the device name to be the same as the `ROS_HOSTNAME` above)
* Specify the device where ROS master will be running in the Web GUI
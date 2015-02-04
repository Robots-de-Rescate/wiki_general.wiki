# ROS
[Robot Operating System](http://www.ros.org) (ROS) is a software development tool for creating applications for robots. ROS provides libraries, visualizers, package management and processes running under this operating system are divided into several nodes that can transmit and receive information between them; it''s also under an open source license, because of these characteristics, Kauil runs under this operating system.

## Kauil ROS nodes 
![Kauil Nodes](https://github.com/Robots-de-Rescate/Kauil_ROS/blob/master/img/ROSNodes.jpg)
Two computers are used in order to operate the robot and create the map. As it is explained in the image, there are nodes that run on the computer that kauil has, and the rest of them run on the remote station computer.

* [rviz](http://wiki.ros.org/rviz) is a ROS package that visualizes in 3D the cloud of points obtained from the laser sensor Hokuyo.

* [dynamic_reconfigure](http://wiki.ros.org/dynamic_reconfigure) is a ROS package that enables node configuration even though if the node is already running in the system.

* [gmapping](http://wiki.ros.org/gmapping) is a ROS package that creates a 2D map from the Hokuyo laser data and the robot position data.

* [hokuyo_node](http://wiki.ros.org/hokuyo_node) is a ROS package that contains the drivers for the Hokuyo laser sensor.

To obtain a description of the rest of the ROS packages running in the Kauil robot, refer to the README files located in each ROS package directory in [Kauil_ROS](https://github.com/Robots-de-Rescate/Kauil_ROS) repository.

## Starting ROS in Kauil

In order to avoid running each node individually, the [roslaunch](http://wiki.ros.org/roslaunch) tool is used to run all the nodes with just one command. All the files required for the roslaunch command are located in the [roslaunch directory](https://github.com/Robots-de-Rescate/Kauil_ROS/tree/master/rosLaunch) of the kauil_ROS repository.

Because Kauil has a microcontroller and the Hokuyo laser scanner connected via USB, the USB port in which they are connected has to be identified and stored in a variable that is going to be used by ROS to locate them. For this  reason and to save time, a script was created that automatically creates the variables and runs the roslaunch file. They can be found on the [Scripts directory](https://github.com/Robots-de-Rescate/Kauil_extras/tree/master/scripts) of [kauil_extras](https://github.com/Robots-de-Rescate/Kauil_extras) repository. 

1. Under a linux terminal run the script launchKauil.sh 
 
`sh launchKauil.sh`
 
## Starting ROS nodes in the remote station

1. Under a linux terminal run the roslaunch command 
 
`roslaunch robotKauil.launch`
 
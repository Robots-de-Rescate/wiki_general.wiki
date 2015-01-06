# ROS
[Robot Operating System](http://www.ros.org) (ROS) is a software development tool for creating applications for robots. ROS provides libraries, visualizers, package management and the processes running under this operating system are divided into several nodes that can transmit and receive information between them; also it is under an open source license, because of these characteristics and some other reasons, Kauil runs under this operating system.

## Kauil ROS nodes 
![Kauil Nodes](https://github.com/Robots-de-Rescate/Kauil_ROS/blob/master/img/ROSNodes.jpg)
Two computers are used in order to operate the robot and create the map. As it is explained in the imge, there are nodes that runs on the computer that kauil has, and the rest of the nodes runs on the remote station computer.

* [rviz](http://wiki.ros.org/rviz) is a ROS package that visualises in 3D the cloud of points obtained from the laser sensor Hokuyo.

* [dynamic_reconfigure](http://wiki.ros.org/dynamic_reconfigure) is a ROS package that enables node configuration even though if the node is already running in the system.

* [gmapping](http://wiki.ros.org/gmapping) is a ROS package that creates a 2D map from the Hokuyo laser data and the robot position data.

* [hokuyo_node](http://wiki.ros.org/hokuyo_node) is a ROS package that contains the drivers for the Hokuyo laser sensor.

For obtaining a description of the rest of the ROS packages running in the Kauil proyect, refer to the README files located in each ROS package directory in [Kauil_ROS](https://github.com/Robots-de-Rescate/Kauil_ROS) repository.

## Starting ROS in Kauil

In order to avoid running each node individually, it is used the [roslaunch](http://wiki.ros.org/roslaunch) tool for running all the nodes with one command. 

All the files required for the roslaunch command are located in the [roslaunch directory](https://github.com/Robots-de-Rescate/Kauil_ROS/tree/master/rosLaunch) of the kauil_ROS repository.

Because Kauil has a microcontroller and other sensors connected via USB, the USB port in which they are connected has to be identified and stored in variable that is going to be used by ROS. For this  reason and for saving time, it was created a script that automatically creates the variables and runs the roslaunch file.

On the [Scripts directory](https://github.com/Robots-de-Rescate/Kauil_extras/tree/master/scripts) of [kauil_extras](https://github.com/Robots-de-Rescate/Kauil_extras) repository there are the scripts created for the project. 

1. Under a linux terminal run the script launchKauil.sh 
 
`sh launchKauil.sh`
 
## Starting ROS nodes in the remote station

1. Under a linux terminal run the roslaunch command 
 
`roslaunch robotKauil.launch`
 
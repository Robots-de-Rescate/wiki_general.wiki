Currently Kauil has got two Foscam IP cameras, they are easily controllable through the web interface, but they are not well integrated with ROS or the rest of the system, which makes them unusable in real situations and with the rest of the system. This project aims to integrate these systems together.

**People currently working on this:** Timothee [(timgivois)](https://github.com/timgivois).


### Proposed solution

For this we need to know what packets are being sent by the web interface so that a ROS node can emulate them, maybe there is already code that does this but it should be integrated properly, which means nos simply copying it to our repo, but understanding it and taking only what its needed, if it can be used as a standalone application then instructions on how to install it should be added to the computer configuration article. In any case the creation of this project would require a new node that either does everything or invokes an external library, this node should be added to the launch file so that from now on when the robot starts up we can immediately see the output from the cameras.

In order to control the movement of the cameras we want to use the existing teleoperation node and just add some new keys to it that publishes a camera topic with commands. The code that sends the packets MUST not be added to the teleoperation node because these are different things, we don't want failures of communicating with IP cameras to crash the movement of the actual robot, so this has to be done through a new topic that is published by teleoperation and listened by the new node in charge of talking to the cameras.

### Skills required

**ROS (Creating nodes, launch files):** The creation of a node is required, just like adding it to the existing .launch files to integrate them to the rest of the system.

**Python or C++:** The ROS nodes can be programmed in any of this languages without any major performance differences.

### Related sections of code

[Kauil_ROS repository](https://github.com/Robots-de-Rescate/Kauil_ROS): This repository contains all nodes currently on Kauil, the new node should be added as a new folder here.

[rosLaunch folder](https://github.com/Robots-de-Rescate/Kauil_ROS/tree/master/rosLaunch): This is where the current .launch files reside, they should be modified to include the new nodes for the cameras.

[teleoperation node](https://github.com/Robots-de-Rescate/Kauil_ROS/tree/master/teleoperation): This node is in charge of reading commands from the keyboard and publishing the required topics according to them, new keys should be added to move the cameras.

### Progress
The idea of this project is to enable Kauil to interpret [QR codes](http://en.wikipedia.org/wiki/QR_code) and decode them and locate them in the map, while being general enough to be adapted to webcams and IP cameras.

**People currently working on this**: No one.

### Proposed solution:

We want to be able to read images that come from various types of video because thay may come from the IP cameras or a webcam that may be located on a robotic arm, for this we recommend looking into [image_transport](http://wiki.ros.org/image_transport) which can be used to publish images over topics with normal ROS nodes. then we can just change to which image topic we subscribe the node, which can be one provided by the IP cameras or by the webcam.

To implement the QR decoding algorithm the library [zbar](http://zbar.sourceforge.net/) is the most commonly used, and it provides C++ and python bindings which should simplify the use of it.

We would like that when found, the QR code shows on Rviz in place, maybe with the decoded text beside, for this the [Markers](http://wiki.ros.org/rviz/DisplayTypes/Marker) functionality of Rviz can be used, for this we need the X and Y position of the robot, to get this we can use the tf system by creating a [tf listener](http://wiki.ros.org/tf/Tutorials/Writing%20a%20tf%20listener%20%28C%2B%2B%29) in the QR code node to ask for the position of the /map frame with respect to the /base_link frame at the time the QR code is found, this should provide the X and Y coordinates of where the QR code was found, then the marker can be sent to Rviz.

Because IP cameras are not yet ready, another node gets data from a webcam and publishes a transport_image message should be created, and can be used in the future for the camera on the robotic arm.

In summary, two nodes should be created, one called *QR decoder* that when launched receives a topic name as argument that is from where it should read the image_transport messages, the second node called *webcam* should receive a device located on the /dev directory with the location of the webcam from where it should start getting the data.

Finally these new nodes should be added to the main .roslaunch file so that they are used automatically when launching ROS on Kauil. Some doubts still remain as to how the multiple sources of the image can be implemented easily, when IP cameras are working reliably (see [Project, Add the IP cameras to Kauil](Project,-Add-the-IP-cameras-to-Kauil-through-ROS) they could be set as default input topic for the node on the .roslaunch file, but for starters maybe we should check if a webcam is connected and launch the *webcam* node that publishes a transport_image message with it and launch the *QR decoder* node to subscribe to it automatically, if a camera is not found then none of the nodes should be launched, this can be done by modifying the script we use to launch the robot to set new environment variables that can be tested on the roslaunch file with an if statement (see "If and unless statements" on the [roslaunch XML](http://wiki.ros.org/roslaunch/XML) description).

### Skills required:

**ROS (Creating nodes, launch files):** The output of this whole project is basically a new node, that should be added to the .roslaunch files to work seamlessly with the rest of the system so basic knowledge of ROS is required. Also reading information of some existing ROS nodes is important, these are the following:

* [Rviz](http://wiki.ros.org/rviz): Displays in a graphical interface relevant information of the robot like the map being made, position of the robot tf frames, but for the project we mostly care about the [Markers](http://wiki.ros.org/rviz/DisplayTypes/Marker) functionality.
* [tf](http://wiki.ros.org/tf): Handles all the coordinate systems of the robot, we care specifically about [listeners](http://wiki.ros.org/tf/Tutorials/Writing%20a%20tf%20listener%20%28C%2B%2B%29) to get the position of the robot when the code is found.
* [image transport](http://wiki.ros.org/image_transport): Sends images and video streams like ROS messages.
* [RosLaunch](http://wiki.ros.org/roslaunch): These package launches ROS nodes automatically.

**Python or C++:** The ROS nodes can be programmed in any of this languages without any major performance differences, also the QR code detection library works well for both of them.

**[zbar](http://zbar.sourceforge.net/):** Some documentation about how zbar works and example code should be read to know how to use it either on Python or in C++.

### Relevant repositories, or sections of code

[Kauil_ROS repository](https://github.com/Robots-de-Rescate/Kauil_ROS): Almost all of the code should be added to this repositroy, the new node should be contained in a new folder called "QR decoder" and the webcam node on a folder called "webcam".

[RosLaunch folder](https://github.com/Robots-de-Rescate/Kauil_ROS/tree/master/rosLaunch): This is where the current launch files are located.

[scripts folder](https://github.com/Robots-de-Rescate/Kauil_extras/tree/master/scripts) **on the Kauil_extras respository**: This folder contains the bash scripts used to locate hardware of Kauil and set environment variables so that ROS finds said hardware, looking for web cams can be done here.

### Progress:
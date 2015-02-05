Right now Kauil's mapping capabilities have only been tested on flat terrains, we need to make it more robust so it can still map while being tilted or climbing a surface. Luckily for us this is mostly a software task because hardware is already capable of doing this.

**People currently working on this**: No one.

### Proposed solution:

We need to implement a sensor fusion algorithm on the STM32 that uses the Accelerometer, Magnetometer and Gyroscope to get an accurate description of the orientation of the robot, for this we can use some known and tested algorithms like Madgwick's, we can use almost the exact same library provided by Madgwick himself that is found [here](http://www.x-io.co.uk/open-source-imu-and-ahrs-algorithms/), for this we just need to provide it with real time measurements from the sensors and we will get a quaternion describing the orientation of Kauil, then it can be sent to ROS via USB at a fixed frequency using the timers module.

To get the sensor data, the [Orientation module](https://github.com/Robots-de-Rescate/Kauil_STM32/tree/master/Source/Orientation) includes libraries from ST that implement low level communications with the actual sensor chips, so we just need to call readings from them and pass them to the algorithm.

Sending the data can be the trickiest part, we need to generalize the communication protocol to support more data types so maybe a variable length type of packets should be implemented on the ROS_USB module, this will require us to modify several other modules that use the communication module as well as the STM32_USB ROS node.

Finally to display this data the [Odometry](https://github.com/Robots-de-Rescate/Kauil_ROS/tree/master/odometry) ROS node has to be changed to receive the full quaternion, once its done we think that because [gmapping](http://wiki.ros.org/gmapping) uses the [tf](http://wiki.ros.org/tf) ROS package, it will be capable of manipulating data to keep mapping while the robot is tilted without major changes, as long as we send the appropriate transform by modifying the [tf broadcaster](http://wiki.ros.org/tf/Tutorials/Writing%20a%20tf%20broadcaster%20%28C%2B%2B%29) found on our odometry node.

### Skills required:

**C low level programming, STM32 development environment:** Familiarity with the current code on the STM32 is required so you will be able to modify the Orientation module appropiateley, to get started please read the [STM32 tutorial section](https://github.com/Robots-de-Rescate/wiki_general/wiki/Tutorials#stm32).

**ROS nodes:** The existing ROS node that connects to the STM32 has to be modified to recieve a better type of packages, so you will have to modify the existing node which requires knowledge about ROS subscribers and publishers.

**Python:** The existing ROS node for the STM32 is programmed in Python so knowing the language's syntax is required to understand what is being done currently.

### Relevant repositories, or sections of code

[Orientation module](https://github.com/Robots-de-Rescate/Kauil_STM32/tree/master/Source/Orientation): This is the current module that just reads the magnetometer currently, but has the libraries required to read all the sensors, this is where most of the changes will be done.

[ROS_USB module](https://github.com/Robots-de-Rescate/Kauil_STM32/tree/master/Source/ROS_USB): this module on the STM32 sends the data via USB, and might require substantial changes.

[STM32_USB node](https://github.com/Robots-de-Rescate/Kauil_ROS/blob/master/STM32_USB/src/STM32_USB.py): it handles the reception of data from the STM32 on ROS.

[Timers module](https://github.com/Robots-de-Rescate/Kauil_STM32/tree/master/Source/Timers): It's a module for the STM32 that helps calling functions with a certain frequency and uses just one timer.

### Progress:

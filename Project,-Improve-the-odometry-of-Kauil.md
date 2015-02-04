The main purpose of this project is to fix problems when using Kauil to map zones, the problem of the robot currently is to handle correctly rotations, experiments done on the mapping capabilities of the robot show that most of the time the algorithm can adjust the position and heading of the robot based on where two laser scans were found to be similar, but when entering a new room where there is no information of it before, the new laser scan will most likely be added to the map with the wrong orientation. For more information on the experiments done regarding this see [_'Testing SLAM on Kauil while being teleoperated'_](Testing-the-mapping-capabilities-of-Kauil-while-being-teleoperated).

**People currently working on this:** No one.

### Proposed solution 

Because the main source of error on the orientation was found to be that the magnetometer presents hard iron distortion (for more information on how this was determined read [_'STM32's magnetometer error quantification'_](Error-on-STM32's-magnetometer)), the idea is to compensate this kind of error somehow.

Articles like [this](http://www.vectornav.com/support/library/magnetometer) one present specific mathematical models that compensate for this error, application notes like ST's [AN3192](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/application_note/CD00269797.pdf) on Appendix C describe a method for finding out the calibration parameters by using a simple sequence like rotating slowly around the z axis 360°, other articles like [this](http://cache.freescale.com/files/sensors/doc/app_note/AN4246.pdf) one by Freescale provide more technical description of a calibration method. In any case starting by adding hard iron compensation is the first step, if the error is still meaningful a soft iron calibration method can be implemented.

To implement a calibration sequence of this sort on the robot, to implement this two main approaches exist, one involving adding calibration commands to the communication to the STM32 and making the microcontroller calculate the correction factors and send just the corrected angle after the compensation, the second approach is to change the data being sent from the microcontroller to ROS via USB changing the Compass message, to contain X and Y data instead of just a float representing an angle, then all the processing and compensation will happen on the computer and not on the microcontroller, this would also require a modification on the runtime code of the robot to compensate always before publishing to the /Compass topic. Which of these approaches is better might vary in terms of ease of implementation and simplicity of use for the operator of the robot.

In any case the best way the operator should use this would be to have a ROS launch file like magnetometerCalibration.launch on the [rosLaunch](https://github.com/Robots-de-Rescate/Kauil_ROS/tree/master/rosLaunch) folder that prompted the user to rotate Kauil 360° while doing all the calculations behind to find the hard iron correcting factors either by putting the STM32 in a calibration mode and letting it do all the work, or by doing all the calculations of the calibration factors on a new "calibration" node on the computer found on Kauil. Regardless of the implementation details, a method of storing the calibration factors should be also programmed so that the previous factors can be used, requiring a calibration every time the robot powers up has to be avoided somehow, either by creating a configuration file on the robot that is created automatically by the calibration node, or storing this data on STM32's ROM. 

### Skills required

**C low level programming, STM32 develompent environment:** Both of the solutions proposed require changes on the low level communication to the STM32 board, the approach to make all the compensation on the microcontroller would require more low level programming work though. The [STM32 tutorial section](https://github.com/Robots-de-Rescate/wiki_general/wiki/Tutorials#stm32) will help you get started with this.

**ROS (Creating nodes, launch files):** To implement this several nodes need to be created and other existing ones need to be changed, also a new launch file has to be created so familiarity with the xml syntax they use can help.

**Python or C++:** The ROS nodes can be programmed in any of this languages without any major performance differences, although familiarity with reading and writing files is also needed.

### Related sections of code

[STM32_USB node](https://github.com/Robots-de-Rescate/Kauil_ROS/blob/master/STM32_USB/src/STM32_USB.py): it handles the reception of data from the STM32 on ROS and publishes the /Compass topic

[Orientation module](https://github.com/Robots-de-Rescate/Kauil_STM32/tree/master/Source/Orientation): this module on the STM32 reads the magnetometer and calculates the heading angle.

[ROS_USB module](https://github.com/Robots-de-Rescate/Kauil_STM32/tree/master/Source/ROS_USB): this module on the STM32 sends the data via USB.

### Progress

Date: January 18, 2014

No one is assigned to the project currently, but most of the objectives have already been laid out.

--------

### Future work:

If compensation of soft and hard iron effects proves to be not enough, then an implementation of the algorithm described on the paper [_"Path following control for tracked vehicles based on slip-compensating odometry"_](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=4399228) can improve the error caused on the encoders by the slippage of the tracks.
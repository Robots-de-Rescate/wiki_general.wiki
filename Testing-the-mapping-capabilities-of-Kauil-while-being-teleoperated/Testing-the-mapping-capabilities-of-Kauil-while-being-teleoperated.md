**Date:** December 25, 2014



The objective of these tests was to gather experimental data to be able to fix and improve the mapping procedure of the robot. Two main tests were executed, the first one to on a small but rather complex zone, the second one on a bigger but simpler zone to test other things like battery life, and alternatives to the local network of the lab.

## First test: Lab and its surroundings

The objective of this test was to see how accurate was Kauil when trying to map zones that required the robot to rotate several times and that had uneven room shapes. The surface was always flat, and the peace of movement was rather slow.

Watch this [Youtube video](https://www.youtube.com/watch?v=WqczNgNx1kI&feature=em-upload_owner) to see a detailed recording of the experiment.

#### Testing environment

For this test we used Kauil with batteries for almost everything except the computer on board, which was powered using an extension cable to a power outlet, this was done to allow for long running times because battery life is mostly limited by the consumption of the computer. Both systems were running ROS Fuerte, and Ubuntu 12.04 (the remote station used Elementary OS Luna based on Ubuntu 12.04) the state of the different repositories at the time of testing is listed below:

| Repository                                                       | SHA-1 hash |
| ---------------------------------------------------------------- | ---------- |
|[Kauil_STM32](https://github.com/Robots-de-Rescate/Kauil_STM32)   | bdb04204c7 |
|[Kauil_ROS](https://github.com/Robots-de-Rescate/Kauil_ROS)       | d9ef2459ea |
|[Kauil_extras](https://github.com/Robots-de-Rescate/Kauil_extras) | d348444ba6 |

**Note:** to see how the code on this repositories was at that time use the command `git checkout <SHA-1 hash>` on the local version of the repository and replace `<SHA-1 hash>` for the corresponding hash listed in the table.

#### Results

The following image shows the resulting map created by the system, the red arrows represent the last 100 positions captured by the odometry algorithm.

![First test](Testing-the-mapping-capabilities-of-Kauil-while-being-teleoperated/Test1.png)

The following image has a more detailed description of the results obtained:

![First test annotated](Testing-the-mapping-capabilities-of-Kauil-while-being-teleoperated/Test1Annotated.png)

[Inkscape's SVG file](Testing-the-mapping-capabilities-of-Kauil-while-being-teleoperated/Test1Annotated.svg)


This test shows that mapping works considerably well on flat surfaces, compared to older tests, this one shows that the use of the magnetometer to get orientation information really improved the reliability of the robot when doing rotations. 

But it's still not perfect, when doing rotations the error between the estimated angle and the real angle increases as the robot moves (in the video above you can see how the laser scan and the map start to differ on minute 1:30 for example), when the map updates most of the time it's able to join the new laser scan information to the older one, correct the orientation and put it on the /map frame, but this does not happen when there is not in enough information in the previous scan to match the new scan to the map, and sadly this is what happens when entering a new room (for example at 18:30 minutes on the video), the first scan does not contain enough redundant information to let the algorithm correct the orientation of it, then the probability of this part being misoriented is very high, and after that it will be used to correct the orientation of further scans inside that room because is the only preexisting information. 

This happened in this test when entering the lab (the room with the red arrows), this room should be perpendicular to the wall but the error on the orientation led to the first scan not being corrected, in the end when the robot returned to the door  some problems can be seen because the algorithm could not figure out how to match the scans to the existing information.

## Second test: Hall towards the elevators

In this test we tried to make a wider map that exceeded the range of the local wireless network of the lab, in order to test the robot for long periods of time and with little aid from lab's equipment.

#### Testing environment

Because we wanted to travel a long distance and the local network didn't had enough range, we opted to use a Nexus cellphone as access point and connect the robot and the remote station to it, creating a local network that moved with us. As a remote station we used a MacBook fully charged, using Parallels and Ubuntu 12.04. The robot this time was completely powered from batteries, and several measurements were taken during testing to monitor the charge of batteries and estimate for how long it could work correctly before they overdischarge and get in a dangerous situation. The versions of the code on the system were the same as before.

#### Results

We drove Kauil through the hallway near the lab, we did this twice, once toward the elevator room, and another one from the elevator room towards the laboratory (we did not try to travel twice the hallway in one run, once a better rotation handling is implemented this could be an interesting test). The result of the firs try was the following map:

![First test](Testing-the-mapping-capabilities-of-Kauil-while-being-teleoperated/Test2a.jpg)

as we can see the robot did a fairly good job at mapping the hall, the scale can't be easily determined and maybe other tests should be done regarding this, but the shape and with seem to be correct, as we can see when the hall ends and we enter an open space where we don't have any information the orientation of the first scan that contains a wall is incorrect and can't be fixed by the algorithm, after this happens almost nothing can be done to interpret correctly the following scans, so the robot loses itself and isn't able to map correctly the outside of the hallway.

The second instance of the test happens in the opposite direction, the resulting map was the one shown below:

![First test](Testing-the-mapping-capabilities-of-Kauil-while-being-teleoperated/Test2b.jpg)

As it can be seen in the middle where the hallway turns slightly to the right, even though the map was being correctly done, the error on the orientation was enough to misalign one scan after the turn, after this the orientation of the rest of the map will be off by some degrees. When we reach the end of the hall, once again the wall to the left is not oriented correctly, it should be at 90 degrees with respect to the hall but it's not, instead it's located at about 120 degrees.

Another thing that can be seen from these images is that tracks of Kauil are now being sensed by the Laser Scanner (small perpendicular lines in the middle of the hallway, that seem to be obstacles), this didn't happen on Test 1 but the reason for this is still unknown, maybe sensitivity of the sensor was changed, or it tilted downwards due to the vibration of the robot.

![Battery discharge tendency](Testing-the-mapping-capabilities-of-Kauil-while-being-teleoperated/ComputerBattery.png)

This graph represents the discharge tendency of a **11.1v 5000mAh** battery connected to the intel computer that kauil has, this battery is the most critical from all the other batteries because the computer consumes more energy than the motors or the electronics. The battery let us operate the robot for creating a map during 65 minutes, which is plenty of time for a competition. 

## Conclusions

In the end the robot seems to have improved since the last version and at least the pose is not randomly changing anymore. In any case there is still improvement that can be done to get a much cleaner map in the future.

Even though we are using just the compass as a source for absolute orientation, there seems to be a problem when doing rotations, a first look on the problem seems to tell us that we are having some hard and soft iron distortions on the magnetic field sensed, this might be caused by tracks on the STM32 discovery boards, our PCB or on the robot itself, in any case a calibration procedure might reduce this problems greatly because mathematical models to this kind of disturbances already exist.

Also, when moving forward the laser scan and the map misalign by a small factor, this might be caused by a small error on the estimation of the transmission relationship that relates turns of the motor with meters advanced by the tracks, maybe an experimental calculation of this parameter would be more accurate.

This corrections should be enough to let the robot make good maps when rotating always in its center of gravity and on flat surfaces, if complex rotations like circles try to be supported, maybe some slippage error will enter the measurements of odometry and it would require compensating algorithms like the one found here [_"Path following control for tracked vehicles based on slip-compensating odometry"_](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=4399228), if non flat surfaces are desired then a much more robust orientation algorithmm should be added, luckily for us the hardware is already set up for this kind of change and it would require only changes on the code.
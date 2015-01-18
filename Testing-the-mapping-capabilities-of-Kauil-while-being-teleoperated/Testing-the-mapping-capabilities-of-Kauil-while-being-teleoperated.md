**Date:** December 26, 2014

The objective of these tests was to gather experimental data to be able to fix and improve the mapping procedure of the robot. Two main tests were executed, the first one to on a small but rather complex zone, the second one on a bigger but simpler zone to test other things like battery life, and alternatives to the local network of the lab.

# First test: Lab and its surroundings

The objective of this test was to see how accurate was Kauil when trying to map zones that required the robot to rotate several times and that had uneven room shapes. The surface was always flat, and the peace of movement was rather slow.

### Testing environment

For this test we used Kauil with batteries for almost everything except the computer on board, which was powered using an extension cable to a power outlet, this was done to allow for long running times because battery life is mostly limited by the consumption of the computer. Both systems were running ROS Fuerte, and Ubuntu 12.04 (the remote station used Elementary OS Luna based on Ubuntu 12.04) the state of the different repositories at the time of testing is listed below:

| Repository                                                       | SHA-1 hash |
| ---------------------------------------------------------------- | ---------- |
|[Kauil_STM32](https://github.com/Robots-de-Rescate/Kauil_STM32)   | bdb04204c7 |
|[Kauil_ROS](https://github.com/Robots-de-Rescate/Kauil_ROS)       | d9ef2459ea |
|[Kauil_extras](https://github.com/Robots-de-Rescate/Kauil_extras) | d348444ba6 |

**Note:** to see how the code on this repositories was at that time use the command `git checkout <SHA-1 hash>` on the local version of the repository and replace `<SHA-1 hash>` for the corresponding hash listed in the table.

### Results

The following image shows the resulting map created by the system, the red arrows represent the last 100 positions captured by the odometry algorithm and are inside the lab, the starting point was on the far left outside of the lab, in front of the biomedics lab, to the right the beginning of the hall can be seen too.

![First test](Testing-the-mapping-capabilities-of-Kauil-while-being-teleoperated/Test1.png)
The following experiments try to quantify the actual error on the orientation that the magnetometer induces on the mapping of the robot described on the previous [tests on SLAM](Testing-the-mapping-capabilities-of-Kauil-while-being-teleoperated) that use the magnetic compass as source of absolute orientation.

The objective was to know if the source of the error could be the hard or soft iron distortion effects, or it might be a more serious thing like faulty hardware. To gain a better understanding on these common problems found when using a magnetometer read [this article](http://www.vectornav.com/support/library/magnetometer) related to it.

### Set up of the experiment

A piece of paper was fixed to a table and a circle with degrees was drawn on it with 0° pointing roughly to the north. After this an STM32 with the code used on Kauil was connected to a laptop on which the STM32_USB node was launched. The command `rostopic echo /Compass` was used to monitor the topic /Compass to know what angle was being sensed by the magnetometer, and sent to the mapping algorithm, the idea was to gather in a chart the expected angle (the one on the piece of paper) and what was being published to the /Compass topic. The versions of the code used were the following:

| Repository                                                       | SHA-1 hash |
| ---------------------------------------------------------------- | ---------- |
|[Kauil_STM32](https://github.com/Robots-de-Rescate/Kauil_STM32)   | 32216d4e1b |
|[Kauil_ROS](https://github.com/Robots-de-Rescate/Kauil_ROS)       | d9ef2459ea |

**Note:** Use `git checkout <SHA-1 hash>` on the local version of the repository replacing `<SHA-1 hash>` for the corresponding hash from the table.

### Results

The experiment was repeated twice, and between these two a cellphone that was almost 40cm away was moved to another place so this shows there is some sensitivity to external magnetic fields that are almost always considered negligible. The results are shown in the following chart (numbers are in degrees):

Expected measurement | Exp 1 | Exp 2
:-------------------:|:-----:|:-----:
0	             | 6.4   |	5.8
22.5	             | 29.2  |	26.8
45	             | 48.4  |	46.9
67.5	             | 65.6  |	61.5
90	             | 82    |	76.6
112.5	             | 96.5  |	93.5
135	             | 107.8 |	102.5
157.5	             | 116.8 |	115.7
180	             | 123.3 |	125.8
202.5	             | 136.4 |	141.91
225	             | 152.8 |	163.2
-112.5	             | -169.4|	-169.1
-90	             | -121.4|	-126.3
-67.5	             | -82.9 |	-86.8
-45	             | -48.8 |	-49.9
-22.5	             | -16.4 |	-20.2

After this the difference between the expected angle and the measured one was calculated and plotted, this would give us some insight of what type of error we might have, if it was constant a simple bias would fix it, if it had another shape then we should expect it to be similar to the one presented by hard iron distortions. The plots of the two experiments are shown in the following pictures.

![Error on Experiment 1](Error-on-STM32's-magnetometer/Exp1Error.png)
![Error on Experiment 2](Error-on-STM32's-magnetometer/Exp2Error.png)

As it can be seen the error is not constant and can be as big as 70° at some point, also variations between the two experiments don't alter in a significant way the shape of the error.

### Simulation

To be sure the hard iron effect was causing this error a simple simulation was done using a spreadsheet, pints were gathered to form a circle as in the article before, then a constant offset was added to the X and Y coordinates and then the arctan2 function was applied on them (this is what the STM32 currently does to calculate the angle of the compass before sending it to the computer) in the end we calculated the same difference between these measurements and the original angles, and it was plotted, the result was this:
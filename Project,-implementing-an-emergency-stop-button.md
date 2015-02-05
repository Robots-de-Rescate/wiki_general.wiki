A lot of times communication is lost with the robot, or the system stalls but Kauil keeps moving without answering to stop commands forcing us to disconnect the batteries which is not a good practice, we want to implement an emergency stop that just issues the command required to stop the motors without restarting everything.

**People currently working on this**: No one.

### Proposed solution:

To implement this we need to add an interrupt on the PC8 pin that calls the function from the [MD03 module](https://github.com/Robots-de-Rescate/Kauil_STM32/tree/master/Source/MD03) that makes the speed of both motors 0. Sending a message using the [ROS_USB module](https://github.com/Robots-de-Rescate/Kauil_STM32/tree/master/Source/ROS_USB) telling an emergency stop happened would be a nice addition but is not strictly required.

We also need to add an actual button to the robot, the circuitry for it is ready in the [Kauil_PCB](https://github.com/Robots-de-Rescate/Kauil_PCB) design but we need to connect the actual button to the 2 pins on the board.

### Skills required:

A list of skills required to work on the project

**C low level programming, STM32 develompent environment:** Almost all of the workload for the project will be on programming the microcontroller which requires C programming at a low level, understanding STM32's repository (refer to the [STM32 tutorial section](https://github.com/Robots-de-Rescate/wiki_general/wiki/Tutorials#stm32) to get more information) and knowing how to develop for the STM32, knowing how STM32F3 family of microcontrllers work can help but it is always expected that people will refer to ST's datasheet and reference manuals for help on the chip.

**Basic ROS:** The node that receives data from the STM32 would have to be modified to interpret that an emergency stop happened, only required if we decide its important to tell ROS when an emergency stop occurs.

### Relevant repositories, or sections of code

[Kauil_STM32](https://github.com/Robots-de-Rescate/Kauil_STM32): Contains all the code of the STM32 for Kauil, it works on a modular way so this system should be understood before adding code to it.

[MD03 module](https://github.com/Robots-de-Rescate/Kauil_STM32/tree/master/Source/MD03): This module on the STM32 is in charge of sending data to the MD03 boards to control the motors' speed.

[ROS_USB module](https://github.com/Robots-de-Rescate/Kauil_STM32/tree/master/Source/ROS_USB): This module on the STM32 is in charge of sending data to the computer via USB, only required if we want to tell ROS about what happened.

### Progress:
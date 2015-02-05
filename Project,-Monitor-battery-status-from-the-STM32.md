Version 2 of the PCB designed for the Kauil has a circuit to read the voltage of all the batteries that power up the robot, still the firmware code required to read this information hasn't been developed yet. Doing this will a allow us to also use the buzzer we have on board to alert the user when a battery is dangerously discharged.

**People currently working on this:** No one.

### Proposed solution

The new design for the [Kauil_PCB](https://github.com/Robots-de-Rescate/Kauil_PCB) implements hardware that enables us to read all batteries with just one ADC from the microcontroller on the STM32, this is done by using the analog multiplexer [HCF4051BEY](http://www.st.com/web/en/resource/technical/document/datasheet/CD00000384.pdf) that allows us to switch from where the input to the ADC will come, as control signals 3 digital pins are used from the STM32, then an op amp is used so we don't need to worry about the ADC's internal resistance.

This all means that code should output binary values on the pins that select the source of measurement (PC0, PC1 and PC2) and read the value from the ADC connected to the output of the op amp (PC3) this shall be done on a regular basis but not as fast as possible, 500ms to 1s should be fine enough, then data read should be sent over USB using the existing communication protocol.

Because the HCF4051BEY multiplexer allows for up to 8 inputs two were connected to pins that can be connected to any external signal as long as it's always below 3V. 

**Warning:** Input 7 was mistakenly connected to the 5V rail on the PCB so NEVER use the combination 111 because this WILL damage the ADC and maybe the whole STM32 board, this is a known issue with the design of the PCB, and has to be fixed in future versions. 

Battery        |  PC2 | PC1 | PC0
-------------- |:----:|:---:|:---:
REG1           |  0   |  0  |  0
REG2           |  0   |  0  |  1
Motor1         |  0   |  1  |  0
Motor2         |  0   |  1  |  1
PC             |  1   |  0  |  0
Mux5           |  1   |  0  |  1
Mux6           |  1   |  1  |  0
5V (DON'T USE!)|  1   |  1  |  1

The proposal is to create a new *Batteries* module for the STM32 that monitors the charge of all batteries, and sends the readings to the computer at constant time intervals so that ROS can interpret them in a higher level. The ROS_USB module currently only sends an ID (char), 2 integers and a float, we think this can handle battery data well by using one of the integers to refer to a measurement index, and the float or other integer to send the actual value of the measurement.

We would also like to start using the Buzzer found on pin PF2 to tell when a battery is very low to prevent it from damaging without people noticing, to do this we just need to call a function that rises the pin to high (having it previously configured it as a digital output). This can be done in the same *Batteries* module or on a new *Buzzer* module.

### Skills required

**C low level programming, STM32 develompent environment:** Almost all of the workload for the project will be on programming the microcontroller which requires C programming at a low level, understanding STM32's repository (refer to the [STM32 tutorial section](https://github.com/Robots-de-Rescate/wiki_general/wiki/Tutorials#stm32) to get more information) and knowing how to develop for the STM32, knowing how STM32F3 family of microcontrllers work can help but it is always expected that people will refer to ST's datasheet and reference manuals for help on the chip.

**Basic ROS:** The node that receives data from the STM32 already exists but will have to be modified so that it correctly interprets data from the batteries and publishes a topic with this information.

### Relevant repositories, or sections of code

[Kauil_PCB](https://github.com/Robots-de-Rescate/Kauil_PCB): Has the design of the PCB, it contains schematics of how the connections were made and exactly how the circuit is found on the actual board.

[Kauil_STM32](https://github.com/Robots-de-Rescate/Kauil_STM32): Contains all the code of the STM32 for Kauil, it works on a modular way so this system should be understood before adding code to it.

[Timers module](https://github.com/Robots-de-Rescate/Kauil_STM32/tree/master/Source/Timers): It's a module for the STM32 that helps calling functions with a certain frequency without requiring a whole timer, in fact it just uses one timer.

[ROS_USB module](https://github.com/Robots-de-Rescate/Kauil_STM32/tree/master/Source/ROS_USB): This module on the STM32 is in charge of sending data to the computer via USB.

### Progress
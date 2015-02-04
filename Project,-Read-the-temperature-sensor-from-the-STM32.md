Kauil uses a [MLX90620](http://www.melexis.com/Infrared-Thermometer-Sensors/Infrared-Thermometer-Sensors/MLX90620-776.aspx) sensor as a replacement for very expensive thermal imaging cameras, this sensor provides us with a 16x4 pixel thermal image that can be used to get enough information about victims while still being cheap enough for us to pay for it. When resources are enough this could be replaced by a real thermal camera, but that's still not the case.

Before we had the STM32 as the main processing unit for data acquisition, an Arduino Mega was used to read the temperature sensor  through I2C and sent everything via USB to a ROS node that read the information and displayed a grid with colors representing the measured temperature values. Now, we don't use the Arduino Mega, and think the STM32 is capable enough of handling this sensor through one of the external ports of the PCB v2.

**People currently working on this:** No one.

### Proposed solution

The idea is to create a new module for the STM32 that reads periodically this temperature sensor via I2C, for this the timers module should be used. The STM32F3 microcontroller has two I2C ports, one has pull up resistors to 3V internally on the discovery board, the other one is connected via pull up resistors to 5V on Kauil's PCB. For the sensor the former one **MUST** be used because it cannot handle more than 3V on its communication lines, this means that the I2C2 port has to be shared with the compass sensor [AN3192](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/application_note/CD00269797.pdf). There is a known problem with the PCB that has disconnected the 3V power pins on the I2C2 connectors, so a jumper wire must be soldered on the bottom of the board to fix this, so that the sensor can be powered up from the 3.3v regulator.

The new module should follow the guidelines established for adding code to the STM32 and be sure not to interfere with the readings from the compass while still sharing the same I2C peripheral, this means some semaphores or mutex shall be implemented to assure this.

The current state of the protocol in charge of sending data via USB to ROS is not suitable enough for sending arrays of data, right now it only sends an ID (char), two integers and a float, so this might require substantial changes to this communication protocols that might affect the way encoders, compass and batteries are sent to the computer, this implies additional complexity to the implementation of this sensor.

### Required skills

**C low level programming, STM32 development environment:** Familiarity with the current code on the STM32 is required to create a new module, to get started please read the [STM32 tutorial section](https://github.com/Robots-de-Rescate/wiki_general/wiki/Tutorials#stm32).

**I2C protocol:** Familiarity with the [I2C's protocol specification](http://www.nxp.com/documents/user_manual/UM10204.pdf) is advised in order to understand how to implement it and what to expect from datasheets from the sensor and the microcontroller's I2C peripheral.

**ROS nodes:** To read data from the sensor on Linux, the existing ROS node that connects to the STM32 has to be modified, so knowing how to create nodes with publishers and subscribes is very useful.

**Python:** The existing ROS node for the STM32 is programmed in Python so knowing the language's syntax is required to understand what is being done currently.

### Related sections of code

[Previous code for the sensor](https://github.com/Robots-de-Rescate/Kauil_extras/tree/master/MLX90620): This folder contains the code that was used on the arduino mega to read the sensor and a pyhton script that displays a grid without using ROS (this was moved to a ROS node, se below)

[Compass communication via I2C](https://github.com/Robots-de-Rescate/Kauil_STM32/tree/master/Source/Orientation): This module from the STM32 uses the peripheral I2C2 to read the Compass, it can be used as an example code to implement the new sensor, and care should be taken to not conflict with it in the new module while using the same peripheral.

[STM32_USB node](https://github.com/Robots-de-Rescate/Kauil_ROS/blob/master/STM32_USB/src/STM32_USB.py): it handles the reception of data from the STM32 on ROS.

[ROS_USB module](https://github.com/Robots-de-Rescate/Kauil_STM32/tree/master/Source/ROS_USB): this module on the STM32 sends the data via USB, and might require substantial changes.

[Timers module](https://github.com/Robots-de-Rescate/Kauil_STM32/tree/master/Source/Timers): It's a module for the STM32 that helps calling functions with a certain frequency without requiring a whole timer, in fact it just uses one timer.

[ROS node that displays tha grid](https://github.com/Robots-de-Rescate/Kauil_ROS/tree/master/MLX90620): ROS node that reads a topic and displays a grid with data from the sensor.

### Progress
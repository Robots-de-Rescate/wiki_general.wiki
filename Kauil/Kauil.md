Kauil was developed to participate in Robocup 2008 in China, it is tries to provides as much mobility as possible without the need of any active flippers, it's mechanical design adapts to rough terrains passively making it much more simple and lowering its cost. The electrical design aims to be portable and provide an environment useful for testing new algorithms requiring a small amount of development effort.

##### Table of Contents  

* [General Description](https://github.com/Robots-de-Rescate/wiki_general/wiki/Kauil#general-description)
* [Mechanics](https://github.com/Robots-de-Rescate/wiki_general/wiki/Kauil#mechanics)
* [Electronics and firmware](https://github.com/Robots-de-Rescate/wiki_general/wiki/Kauil#electronics-and-firmware)
* [Software for the computer](https://github.com/Robots-de-Rescate/wiki_general/wiki/Kauil#software-for-the-computer)
* [How to quickly start the robot](https://github.com/Robots-de-Rescate/wiki_general/wiki/Kauil#how-to-quickly-start-the-robot)

## General Description

Kauil is a tracked robot, the front has a compartment with the two motors (one for each track) and its respective encoders, on top of them the [Hokuyo](https://www.hokuyo-aut.jp/02sensor/07scanner/urg_04lx.html) laser scanner can be found, the middle contains the mechanical transmission and the rear has got a box with the main electronics, below it a compartment of batteries can be found and on top of it an [intel computer](http://www.intel.com/content/www/us/en/motherboards/desktop-motherboards/desktop-board-dn2800mt.html) handles the communications via wi-fi.

![Overview of the robot](Kauil/general-overview.png)

For detailed pictures of the parts of the robot follow the links below:

* [Battery compartment](Kauil/battery-compartment.jpg)
* [Transmission](Kauil/transmission.jpg)
* [Encoder attached to motor](Kauil/encoder.jpg)
* [Wireless interface](Kauil/wireless-interface.jpg)
* [Inside of electronics box](Kauil/general-electronics.jpg)

The following sections will delve into specifics about the Mechanics, the Electronics with the firmware that runs on it, and the software running in the computers of the robot and the base station (mainly Linux configuration and ROS nodes).

## Mechanics

The mechanical design has a passive articulation in the middle that lets it adapt to the terrain it's traveling on. More detailed information can be found in the article [_"Mechanical Platform for the Mobility of a Rescue Robot"_](http://www.cem.itesm.mx/cms/kauil/index.php/proyecto/publicaciones/mechanical-platform-for-the-mobility-of-a-rescue-robot-pdf/detail).

## Electronics and firmware

![Description of electronics](Kauil/general-electronics-annotated.png)

A printed circuit board (PCB) was specifically designed for the robot, it includes an STM32 discovery board as processing platform and has connectors that expose the main peripherals that would be required for use in a robot, such as SPI, I2C, ADC and several GPIO pins, the idea is that sensors will be added to this platform so all communications are done via the same ROS node and the code for the embedded system can be found in the same place, facilitating work between various people on the same code. Using this PCB we are able to read the encoders, control the speed of the motors, communicate via USB to the computer on the robot, power up the Hokuyo and two IP cameras, read the voltage level of each battery and alert when reaching dangerous levels. Schematics and layout of the PCB can be found in its own repository [here](https://github.com/Robots-de-Rescate/Kauil_PCB).

For the speed control of the motors that move the tracks [MD03](http://www.robot-electronics.co.uk/htm/md03tech.htm) boards are used, they are controlled through I2C by the STM32 board using slim connectors to the PCB. The box has a pair of 30A fuses as recommended which are in series with the batteries.

![Description of electronics](Kauil/battery-connectors-annotated.png)

The robot can have up to 6 batteries, two for the motors each one connected directly to a motor through the MD03 boards (connectors are available to put two batteries per motor in parallel but it's discouraged because battery life could be reduced significantly and can be risky), one for the computer, and two for the electronics on the system each of which power up a 12V to 5V [pololu](http://www.pololu.com/product/2110) switching regulator (it's important to note that thus far only the regulator 1 has been used, there has been no need to connect the second regulator, this is the reason why there's only one connector, if the two IP cameras were to be connected the second regulator must be used).

The firmware of the microcontroller tries to be as modular as possible to allow multiple people to work collaboratively while understanding the parts that compose it, it's coded in C using some of the low level ST's peripheral libraries, it reads sensors and communicate with actuators, implements the communication via USB, and has a very basic scheduling systems to generate function calls at specific time intervals. For a more detailed explanation of the code we recommend reading information found in the [repository](https://github.com/Robots-de-Rescate/Kauil_STM32) itself.

## Software for the computer

Kauil uses two computers to work correctly, one of them is on board of the robot, this one connects wirelessly (via wi-fi) to a local network (we have a local network on the lab with our own router because the institutional network filters ports and does not allow to use ping or ssh), the other one is the remote station from where the robot will be teleoperated, any computer correctly configured could serve as a remote station, in theory multiple remote stations could be implemented to control different parts of the robot. Both computers use Ubuntu, so familiarity with the command line on Linux can be helpful, also Git is used as a version control system, and the recommended interface is the command line too.

A much more detailed guide on how to configure the computers for the robot can be found [here](Kauil-computer-configuration).

## How to quickly start the robot

If both computers are configured properly as described [here](Kauil-computer-configuration), then the following steps will launch all the system required to teleoperate the robot and make a map of the places it is going through:

1. Make sure batteries are charged, and connect one battery per motor, one to the regulator connector and one to the computer (this battery can be omitted if the power cord to the wall is being used, sometimes this is better for long testing periods because the battery won't last log enough and can over-discharge) see [this](Kauil/battery-connectors-annotated.png) for reference.

2. Turn on the computer on the robot, and wait for a blue light on the [wi-fi interface](Kauil/wireless-interface.jpg) to start blinking, this means the computer booted up correctly and is connected to a wireless network (by default it will try to connect to the lab's network).

3. Connect the remote station to the same local network as the robot, open a terminal (ctrl+alt+t) and test the communication with the command `ping robot.local` if everything is right messages should start to appear constantly, use ctrl+c to stop it. If this works, use the command `ssh kauil_intel@robot.local`, it should ask for the password to create an SSH session and be able to control the computer on the robot remotely (the first time it will ask to add some keys). If any of these commands is not working, maybe the robot connected to a different local network than the remote station, if this is the case, then a monitor, mouse and keyboard can be connected to the computer on the robot to check this. If they are both connected to the right network then the problem is most likely the DNS resolution over the network, this can happen when using virtual machines in the remote station and not configuring the network interface of it correctly.

4. Execute the command `sh ~/Kauil_extras/scripts/launchKauil.sh` over SSH, this command will run [this script](https://github.com/Robots-de-Rescate/Kauil_extras/blob/master/scripts/launchKauil.sh) that locates the correct files on the `/dev` folder of the used hardware (currently the STM32 and the Hokuyo), sets environment variables for them and calls roslaunch with a [.launch file](https://github.com/Robots-de-Rescate/Kauil_ROS/blob/master/rosLaunch/robotKauil.launch) that runs the nodes for the robot using this information. If everything is working correctly no red errors should appear in the prompt.

5. Open another terminal on the remote station (ctrl+alt+t) and execute the command `roslaunch ~/fuerte_workspace/rosLaunch/estacionRemota.launch`, this will open some windows like rviz, the first time on rviz click on add map, and choose the right topic in its parameters, then switch to the terminal window and use the arrows to move the robot, it should start moving and the map should start to update.

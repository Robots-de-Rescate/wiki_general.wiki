Kauil was developed to participate in Robocup 2008 in China, it is tries to provides as much mobility as possible without the need of any active flippers, it's mechanical design adapts to rough terrains passively making it much more simple and lowering its cost. The electrical design aims to be portable and provide an environment useful for testing new algorithms requiring a small amount of development effort.

## General Description

Kauil is a tracked robot, the front has a compartment with the two motors (one for each track) and its respective encoders, on top of them the [Hokuyo](https://www.hokuyo-aut.jp/02sensor/07scanner/urg_04lx.html) laser scanner can be found, the middle contains the mechanical transmission and the rear has got a box with the man electronics, below it a compartment of batteries can be found and on top of it an [intel computer](http://www.intel.com/content/www/us/en/motherboards/desktop-motherboards/desktop-board-dn2800mt.html) handles the communications via wi-fi.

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

Kauil uses two computers to work correctly, one of them is the one on board of the robot, this one connects wirelessly (via wi-fi) to the local network of the lab, the other one is the remote station from where the robot will be teleoperated, any computer correctly configured could serve as a remote station, in theory multiple remote stations could be implemented to control different parts of the robot. Both computers use Ubuntu, so familiarity with the command line on Linux can be helpful, also Git is used as a version control system, and the recommended interface is the command line too.

Both computers need to have [ROS properly installed](http://wiki.ros.org/ROS/Installation) the current distro being used is Fuerte (installation instructions specific to ROS fuerte can be found [here](http://wiki.ros.org/fuerte/Installation)), right now the operating system used is Ubuntu LTS 12.04 but because support for it is going to end soon, migration to a newer operating system is important, and because Fuerte is not available in newer operating systems, the ROS distribution should be updated too.

The configuration required for ROS to work is described below, and it's similar to the one suggested by the introductory tutorials, but not exactly the same, we recommend understanding what the lines added to ~/.bashrc do before using ROS. All code that ROS requires is found in the [Kauil_ROS repository](https://github.com/Robots-de-Rescate/Kauil_ROS) and it's exactly the content of the ROS workspace on both computers of the system (which is set to the folder ~/fuerte_workspace on both of them too), the idea is that all ROS nodes are in both machines so the decision of where will each node run is only a matter of choosing a specific .launch file from the [rosLaunch folder](https://github.com/Robots-de-Rescate/Kauil_ROS/tree/master/rosLaunch) on the repository.

### Configuration of the computer on the robot

This computer must meet the following requirements; when appropriate commands to install or set the configuration are shown too, where <ROS_distro> is replaced by the distribution of ROS being used (fuerte, groovy, indigo etc).

* Hokuyo nodes for ROS.

        sudo apt-get install ros-<ROS_distro>-laser-drivers

* SSH server.

        sudo apt-get install openssh-server

* The hostname must be robot (see [how to change the hostname on Ubuntu](http://askubuntu.com/questions/9540/how-do-i-change-the-computer-name)), but it's important to note that because Ubuntu uses avahi (see [here](http://askubuntu.com/questions/4434/what-does-local-do)) when pinging or using ssh the actual hostname used is robot.local .

* Wireless interface (for Ubuntu 12.04 [this](https://github.com/Robots-de-Rescate/Kauil_extras/tree/master/TEW-684UB) driver must be installed to use the TEW-684UB interface, Ubuntu 14.04 has this driver already in it).
* Git

        sudo apt-get install git

* The Kauil_ROS repository must be cloned into the ~/fuerte_workspace folder

        git clone https://github.com/Robots-de-Rescate/Kauil_ROS.git ~/fuerte_workspace

* The ~/.bashrc file has to have the following lines in the end:

        source /opt/ros/<ROS_distro>/setup.bash
        export ROS_PACKAGE_PATH=~/fuerte_workspace:$ROS_PACKAGE_PATH
        export ROS_WORKSPACE=~/fuerte_workspace
        export ROS_HOSTNAME=robot.local
        export ROS_MASTER_URI=http://robot.local:11311

### Configuration of the remote station

The remote station can be any computer that is connected to the same local network than the robot either using a cable to the router, or via wi-fi.

* Rviz nodes must be installed and working (this means video drivers have to be working properly in some machines).

For ROS fuerte use:

        sudo apt-get install ros-fuerte-visualization

For any newer distro use:

        sudo apt-get install ros-<ROS_distro>-rviz

* Git

        sudo apt-get install git

* The Kauil_ROS repository must be cloned into the ~/fuerte_workspace folder

        git clone https://github.com/Robots-de-Rescate/Kauil_ROS.git ~/fuerte_workspace

* The ~/.bashrc file has to have the following lines in the end:

        source /opt/ros/<ROS_distro>/setup.bash
        export ROS_PACKAGE_PATH=~/fuerte_workspace:$ROS_PACKAGE_PATH
        export ROS_WORKSPACE=~/fuerte_workspace
        export ROS_HOSTNAME=`hostname`.local
        export ROS_MASTER_URI=http://robot.local:11311

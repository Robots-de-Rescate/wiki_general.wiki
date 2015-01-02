# Kauil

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

A PCB was specifically designed for the robot, it includes an STM32 discovery board as processing platform and has connectors that expose the main peripherals that would be required for use in a robot, such as SPI, I2C, ADC and several GPIO pins, the idea is that sensors will be added to this platform so all communications are done via the same ROS node and the code for the embedded system can be found in the same place, facilitating work between various people on the same code.

## Software for the computer
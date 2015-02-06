Right now, the team has got two main robots, the first one is Kauil for which the mechanics are already completed as well as the electronics and most of the programming, so it can be a platform for algorithm testing or trying to add other sensors. The second robot is Xaac, it is still at early stages of development and the main goal for it to fix some mobility problems we found while using Kauil. Next we list the tasks, that we think can lead us to accomplish our goals successfully.

If you are writing a new project page please use the [Project page template](Project-page-template) as an example, click on edit page and copy its source to a new one and modify it accordingly.

* **[Improve the odometry of Kauil](Project,-Improve-the-odometry-of-Kauil):** Calibration of the magnetometer and experimetal calculaton of the transmission constants, in order to fix the accuracy of the odometry. (low level C, STM32F3 microcontroller, ROS)

* **[Make Kauil work on uneven terrains](Project,-Make-Kauil-work-on-uneven-terrains):** We need to make Kauil more robust so that it can work on uneven terrains, as opposed to flat surfaces which is what is currently does. (low level C, STM32F3 microcontroller, ROS, Python)

* **[Read the charge of the batteries from the STM32](Project,-Monitor-battery-status-from-the-STM32):** Implement the programming needed on the STM32 in order to measure the voltage of each battery by using the circuit designed in the PCB Kauil v.2. (low level C, STM32F3 microcontroller, ROS, Python)

* **[Implementing an emergency stop button](Project,-implementing-an-emergency-stop-button):** We need an emergency stop button that just sends a command to the MD03 and not just shuts them down. (low level C, STM32F3 microcontroller)

* **[Read the temperature sensor from the STM32](Project,-Read-the-temperature-sensor-from-the-STM32):** Add to the code on the STM32 the required to read the sensor MLX90620, and update the ROS node to read from the STM32 and not an Arduino Mega. (low level C, STM32F3 microcontroller, ROS, Python)

* **[Add the IP cameras to Kauil through ROS](Project,-Add-the-IP-cameras-to-Kauil-through-ROS):** Integrate to the system a way of manipulating and getting video from the IP cameras, by using the existing teleoperation node. (ROS, Python or C++)

* **[Integrate a QR detection system that works from ROS](Project,-Integrate-a-QR-detection-system-that-works-from-ROS):** Create the required ROS nodes to be able to decode QR codes from video input coming from various sources, including the IP cameras and webcams (ROS, C++ or Python).

* **[Upgrade the distributions of ROS and Ubuntu](Project,-Upgrade-the-distributions-of-ROS-and-Ubuntu):** Some of the components of the current code are outdated, it's important to check compatibility and try or best to upgrade (Linux, ROS, High level programming).

* **[Fix Kauil's transmission shaft](Project,-Fix-Kauil's-transmission-shaft):** We found that one of the tracks is slipping and does not move while the transmission is, this messes up the odometry and provides erroneous measurements. (Mechanics, manufacturing)

* **[Replace the hard drive of Kauil](Project,-Replace-the-hard-drive-of-Kauil):** Replace the hard drive of the Intel computer that Kauil has for a solid state-drive for improving performance against physical shock.

* **[Buy a power source for Kauil](Project,-Buy-a-power-source-for-Kauil):** Buying a power source would let us test things for longer periods of time without worrying for the batteries over discharging or wearing them out.

* **[Modify the boot process of Kauil](Project,-Modify-the-boot-process-of-Kauil):** The power consumption of the computer that kauil has, is limiting the time of operation of the robot, by disabling the GUI of the computer the power consumption could decrease (Linux).

* **[Update the mechanical design of Xaac](Project,-Update-the-mechanical-design-of-Xaac):** Revisit the mechanical design of the robot, so the repository has exactly what will be assembled. (CATIA, Physics)

* **[Implement low level programming on STM32 for Xaac](Project,-Implement-low-level-programming-on-STM32-for-Xaac):** Use the existing STM32 repository as reference, create a new one with code necessary for Xaac, this means implementing the communication with the Sabertooth boards for speed control, and the kangroo boards for position control (Low level C programming, STM32 development).

* **[Design the electronic system for Xaac](Project,-Design-the-electronic-system-for-Xaac):** We need to create a new PCB for Xaac based on the PCB we created for Kauil (Basic electronics, PCB layout software).

* **[Establish the licencing terms of our repositories](Project,-Establish-the-licencing-terms-of-our-repositories):** We need to choose licences for all of our repositories depending on the type of content of each of them, its legal status and the institution's too. (Legal advice)

* **[Get sponsors that can provide resources to further the progress of the team](Project,-Get-sponsors-that-can-provide-resources-to-further-the-progress-of-the-team):** We need resources so that we can accomplish the goals of the team, this involves a lot of work and time understanding our needs and sharing them with others so we can progress towards accomplishing our goals. (Communication abilities)
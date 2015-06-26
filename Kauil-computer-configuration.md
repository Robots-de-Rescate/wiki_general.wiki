Kauil uses two computers, one on the robot, and another one from where it will be controlled (remote station) this one can be any computer as long as it has Linux (either installed natively or using a virtual machine like VirtualBox or Parallels, when using a virtual machine care should be taken so that network can work properly with SSH, bridged mode works well most of the time).

The configuration required in each computer for Kauil to work is described below, some of the configuration is common to both systems and there is some specific to each. In any case every time <ROS_distro> appears it must be replaced by the ROS distribution being used (fuerte, groovy, indigo etc.).

## Configuration common to both computers

* **Linux:** Some Linux distribution supported by ROS must be installed, the one currently being used is Ubuntu 12.04 but because it's old and support for it is going to end soon, migration to a newer distribution is required.

* **Git:** To install it use the following command:

        sudo apt-get install git

* **ROS:** The current distro used is Fuerte for which installation instructions can be found [here](http://wiki.ros.org/fuerte/Installation) but we need to try to use a newer version of it (installation instructions for the newest distro can be found [here](http://wiki.ros.org/ROS/Installation)) and check our code still works correctly because fuerte is no longer supported in newer Linux distributions.

* **ROS Configuration:** The configuration for ROS are some lines that have to be added to the ~/.bashrc file, it's similar to the one suggested by the introductory tutorials, but not exactly the same, we recommend understanding what these lines do before using them. You can use `gedit ~/.bashrc` to edit the file and paste these lines in the end.

        source /opt/ros/<ROS_distro>/setup.bash
        export ROS_PACKAGE_PATH=~/fuerte_workspace:$ROS_PACKAGE_PATH
        export ROS_WORKSPACE=~/fuerte_workspace
        export ROS_HOSTNAME=`hostname`.local
        export ROS_MASTER_URI=http://robot.local:11311

* **ROS workspace:** The configuration above sets the ROS_Workspace to the folder `~/fuerte_workspace`, the content of this workspace in both computers is found on the [Kauil_ROS repository](https://github.com/Robots-de-Rescate/Kauil_ROS). We do this because we want all the ROS nodes creates by us to be in one place and to be able to launch them in any of the two computers so the decision of where will each node run is only a matter of choosing a specific .launch file from the [rosLaunch folder](https://github.com/Robots-de-Rescate/Kauil_ROS/tree/master/rosLaunch) on the repository. To clone the repository to the `~/fuerte_workspace` folder use the following command:

        git clone https://github.com/Robots-de-Rescate/Kauil_ROS.git ~/fuerte_workspace

## Configuration of the computer on the robot

After configuring the common setup for both computers, the computer on the robot must also have the following configuration.

* **Hokuyo drivers for ROS:** They probably are already installed but one might need to install them manually.

        sudo apt-get install ros-<ROS_distro>-laser-drivers

* **add user to dialout group:** When a serial device is mounted (the STM32 and the Hokuyo in our case) only root and users of the dialout group can read and write to them, the following command will add the user kauil_intel to that user group.

        sudo adduser kauil_intel dialout

* **SSH server:** To install it use the following command:

        sudo apt-get install openssh-server

* **Hostname:** The hostname must be `robot` (see [how to change the hostname on Ubuntu](http://askubuntu.com/questions/9540/how-do-i-change-the-computer-name)), but it's important to note that because Ubuntu uses avahi (see [here](http://askubuntu.com/questions/4434/what-does-local-do)) when pinging or using ssh the actual hostname used is `robot.local`.

* **Wireless interface:** For Ubuntu 12.04 [this](https://github.com/Robots-de-Rescate/Kauil_extras/tree/master/TEW-684UB) driver must be installed to use the TEW-684UB interface, newer versions of the Linux kernel like the one on Ubuntu 14.04 have this driver already in it.

* **Kauil extras:** [This repository](https://github.com/Robots-de-Rescate/Kauil_extras) has some scripts to ease the automatic launch of the system, it must be cloned to the home repository using the following command:

        git clone https://github.com/Robots-de-Rescate/Kauil_extras.git ~/Kauil_extras

## Configuration of the remote station

The remote station can be any computer that is connected to the same local network than the robot either using a cable to the router, or via wi-fi. The configuration steps required are:

* **Rviz ROS node:** It must be installed and working, this means video drivers have to be working properly in some machines with advanced graphic cards.

To install it for ROS fuerte use:

        sudo apt-get install ros-fuerte-visualization

For any newer ROS distro use:

        sudo apt-get install ros-<ROS_distro>-rviz
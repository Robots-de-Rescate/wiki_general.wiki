The computer on board of Kauil is what currently limits our battery life, we think it's mostly due to all the processes spawned by Ubuntu that we are not really using, so we want to disable almost everything besides the wireless communication and the SSH server for communicating with the robot. Also while we are at it, it would be nice if we could launch ROS on Kauil automatically at startup.

**People currently working on this**: No one.

### Proposed solution:

Ubuntu uses [Upstart](http://upstart.ubuntu.com) to manage the boot process of the operating system, so mostly what we have to use is learn how to modify it to disable the execution of most of the graphical interface, and the script found on [Kauil_extras](https://github.com/Robots-de-Rescate/Kauil_extras/tree/master/scripts) that we use to launch Kauil all the time.

We have to take care with network connections because we want the wifi to be set up automatically to the local network of the lab, also we want to be able to change the network connection or debug it through the command line so maybe we will have to look up the command `nmcli` and document the most common uses of it somewhere on the wiki.

Also, some time back we tried to launch ROS automatically by using systemV but we ran into several problems one of them being that we had to launch the wifi driver from it too, so by the time we launched our script we still didn't had internet so roscore would not work (it didn't found its own IP and could not open ports), so this time when using Upstart we need to use its conditional execution capabilities to wait for the network to be up and after that launch ROS. Also this may be simpler when upgrading to Ubuntu 14.04 (see [Project, Upgrade the distributions of ROS and Ubuntu](Project,-Upgrade-the-distributions-of-ROS-and-Ubuntu) ) because most likeley we won't have to launch the driver for the wifi interface from Upstart but it will be launched automatically.

### Skills required:

**Linux:** We need people that's willing to delve deeply into the boot process of Ubuntu, this can provide a lot of insight on how Ubuntu or more generally Linux work.

### Relevant repositories, or sections of code

[launchKauil.sh script](https://github.com/Robots-de-Rescate/Kauil_extras/tree/master/scripts): This is the script we use to launch the most up to date version of the robot, so this is what Upstart should run while booting.

[Wireless driver installation instructions](https://github.com/Robots-de-Rescate/Kauil_extras/tree/master/TEW-684UB): As of Ubuntu 12.04 we had to manually install the driver of the wireless interface, the installation involves adding lines to a startup file of the deprecated system V which can make Upstart not know or be able to launch the internet network, so if we have still not yet upgraded to Ubuntu 14.04 which should simplify things, you might want to look here to know how the driver is installed.

### Progress:
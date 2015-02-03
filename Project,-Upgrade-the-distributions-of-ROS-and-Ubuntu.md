Currently we use ROS Fuerte, and Ubuntu 12.04 but they are mostly out of date. We need to upgrade them to a newer version so that we can keep up to date with developments being done right now.

**People currently working on this**: No one.

### Proposed solution:

We propose to migrate to a much more recent version of Ubuntu and ROS by the time of writing the most up to date versions are Ubuntu 14.04 and ROS Indigo. We need to make sure all that is working right now still works after the change, this is: teleoperation through keyboard, mapping and wireless communications. The most important nodes that have to still work after the change are: teleoperation, odometry, STM32_USB, rosLaunch.

The biggest change that occurred after ROS Fuerte was the change from rosbuild to catkin, and this was the reason why the transition wasn't easy and some people (like us) chose to stay behind, right now rosbuild is mostly deprecated, and almost all new packages are to be built using catkin, so we no longer need nor can stay behind if we want to have improvements on the algorithms and nodes we use. So, we need to check the new structure of nodes and change all our nodes accordingly for this please refer to the [rosbuild to catkin migration guide](http://wiki.ros.org/catkin/migrating_from_rosbuild).

Additionally we must update the [Kauil computer configuration](Kauil computer configuration) page to reflect any changes to packages, because beside the ROS distro name, some packages have changed names through versions. Also for example the wifi interface driver installation is no longer required with the new Linux kernel that comes with Ubuntu 14.04 so this can be removed from here and from the [Kauil_extras](https://github.com/Robots-de-Rescate/Kauil_extras/tree/master/TEW-684UB) repository, other things may change too so it's important to be aware that updates should be documented in these places too.

So, what need to be done is to basically reinstall a clean version of a newer operanting system and follow the preexisting [computer configuration guide](Kauil computer configuration) while fixing any issues that are encountered, then the [quick startup guide](https://github.com/Robots-de-Rescate/wiki_general/wiki/Kauil#how-to-quickly-start-the-robot) should be followed to see if the system still works as before. This can be a really good way of gaining understanding of how the internals of the robot work so we encourage any newcomers to accomplish this task.

Additionally to upgrading once, it is important that we try our best to keep up to date with the versions of these software, the change from Fuerte to Groovy was a big one, but since it there haven't really been much backward incompatible upgrades that can take much time to solve, but as new distros come out they pile and worsen the situation more, if we decided to keep updated every 6 months or every year by doing small upgrades, they will be simpler and the amount of new features we would have in our hands are very significant, so we should try to do this. In the end instead of chasing the ROS developers we should start to contribute to the new releases of ROS distros and make our work part of the bleeding edge versions of the software.

### Skills required:

**Linux:** You need how to use and install Linux on a system via USB, and be able to install all the components of the robot.

**ROS:** You should be familiar with ROS because some packages need to be changed, and maybe some code incompatibilities will be found when upgrading, fixes should be committed to solve these kind of issues.

### Relevant repositories, or sections of code

[Kauil computer configuration guide](Kauil computer configuration): Describes the procedure to get an installation of the computers on Kauil working.

[Kauil startup guide](https://github.com/Robots-de-Rescate/wiki_general/wiki/Kauil#how-to-quickly-start-the-robot): Describes the current way the most up to date and complete version of the robot should be launched.

### Progress:

### Future work:

Once we accomplish this, a lot of exciting features will be at our disposal that will help us accomplish very interesting things:

+ [rqt](http://wiki.ros.org/rqt) now offers a new GUI framework that allows us to modify and dock elements on a unified interface instead of having a lot of windows flying around, better keyboard capture could be added, debugging info that isn't cluttered by keystrokes used for teleoperation, custom viewports for both IP cameras, real time status of the battery charge, or a 3D depiction of the state of the robot (position) that in Xaac could include the state of flippers or the robotic arm.

+ [catkin](http://wiki.ros.org/catkin/conceptual_overview) provides the ability to install ROS packages, which can lead to a much more unified and simpler way of installing the machines than our current [computer configuration guide](Kauil computer configuration) if most of this were to be automated with scripts then we could upgrade ROS and Ubuntu distros very easily in almost no time.

+ A lot of work has been done to update the [Point Cloud Library](http://pointclouds.org/) which will facilitate the addition of 3D mapping, or the use of a Kinect with the system.

+ Also the use of OpenCV libraries has been simplified to ease the installation and keep them updated (which currently we can't) so this might improve a lot the quality of any image processing that we choose to do (like face recognition).
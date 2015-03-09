This page lists some of the tutorials we have or links to the ones we think will help you gain some understanding of related issues to the team. The most basic skills someone in the team needs to know are Linux, Git and ROS, but several other more technical tutorials are listed too.

## Linux
[Linux](http://en.wikipedia.org/wiki/Linux) is the operating system we use on our robots, it's free and has a very permissive licence which makes it ideal for experimentation and educational purposes. There are a lot of Linux versions but we recommend installing Ubuntu, there are also a lot of ways to install it depending on your machine or several other factors this is why we recommend reading the [official Ubuntu installation guide](https://help.ubuntu.com/community/Installation) (**Note:** Our computers run Ubuntu natively so if you use a virtual machine then some things may differ or not work properly). These are some resources to get you started using Linux after you have it installed:

+ [Linux command line Tutorial for Beginners](http://www.ee.surrey.ac.uk/Teaching/Unix/)
+ [Introductory course to Linux](https://www.edx.org/course/introduction-linux-linuxfoundationx-lfs101x-2#.VKzneMaJnww)

It is recommended see all the content of these two tutorials for Linux, because they have concepts used in our projects through all their chapters. You could choose one of the two listed, *Introductory course to Linux* is a much more complete tutorial. Also in case you forget this [Linux command line Cheat Sheet](http://cli.learncodethehardway.org/bash_cheat_sheet.pdf) is a summary of the most used commands on the terminal.

## Git

[Git](http://git-scm.com/) is a robust and flexible [distributed version control system](http://en.wikipedia.org/wiki/Distributed_revision_control) that lets us collaborate and keep revisions of our projects. These are some useful resources for learning about it:

+ [Git tutorial 1](http://git-scm.com/book/en/v2): This link is a book that will help you to understand git, section 1.5 explains how to install Git and chapter 2 is a fast way to understand git. This book is more recommended to read than the git tutorial 2.
+ [Git tutorial 2](https://try.github.io/levels/1/challenges/1)
+ [Git tutorial 3](https://www.udacity.com/course/ud775)

## ROS
[ROS](http://www.ros.org/) is a meta operating system that provides a lot of libraries for code commonly used on robots. It facilitates development and communication of processes within the robot. It has a very active community that shares code to make research on different fields.

+ [How to install ROS on Ubuntu 14.04](http://wiki.ros.org/indigo/Installation/Ubuntu)
+ [ROS tutorials](http://wiki.ros.org/ROS/Tutorials)

**Note**: These tutorials are just for knowing the basics. In the team's projects, some concepts that are not included in the tutorials might be used, to see how we configure our systems on Kauil please refer to the [Kauil computer configuration guide](Kauil computer configuration).

## STM32
Working collaboratively on an embedded systems project like the code for the STM32 is not easy, this is why we have created a set of guides that try to get people started with a similar environment and to explain how the code is organized.

The code for the STM32 for Kauil can be found on the [Kauil_STM32](https://github.com/Robots-de-Rescate/Kauil_STM32) repository, and all the source is organized on the `/Source` folder by modules (subfolders) which provide a functionality for the system. The idea is that people should add new modules to the project instead of adding for example, everything to the main function which would end up in a complete and unmanageable mess. Obviously when working on a team coordination is required so that we don't conflict with others' work.

These are some guides that we put together to get you developing for the STM32 on our projects:

+ [How to start developing for Kauil on the STM32 using Windows or Linux](Setting-up-a-development-environment-for-the-STM32)
+ [How to add new modules to the code for the STM32](Adding-new-modules-to-the-STM32-code)

While you develop you **will have** to read documentation about several systems we are using, here is a list of the basic documentation we think you will need, downloading everything locally to your PC can be really useful for fast reference:

+ [UM1581 Description of STM32F30xx/31xx Standard Peripheral Library](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/user_manual/DM00068049.pdf): This file explains the programming model of the STM32F3 microcontroller, it's the **most important** piece of documentation because it explains how you will write C code to talk to the hardware, we recommend reading it carefully (At least the first 45 pages). Its important to know the difference between "Direct register Access" and "Peripheral driver access" because there can be a lot of performance issues with using the second one, the first one is recommended as a more concise and fast option.

+ [CMSIS specification](http://www.arm.com/products/processors/cortex-m/cortex-microcontroller-software-interface-standard.php): This is a specification of what the basic functionality of an ARM microcontroller should be, as such ST has made sure to implement it here. All peripheral drivers shown before are built upon this specification, and other important things like the sysTick peripheral are described here as well. You will have to register to get access to it, but it's free.

+ [STM32F303xB/STM32F303xC Datasheet](http://www.st.com/web/en/resource/technical/document/datasheet/DM00058181.pdf): This is a small datasheet of specifics about the STM32F303xB/STM32F303xC family of microcontrollers, and our specific microcontroller the **STM32F303VCT6** (see section 8 for the characteristics of this particular part). Here you will find pin mappings (and pin alternate functions available), memory mappings, which and how many peripherals are available as well as a summary of it characteristics. Also electrical characteristics and package information can be found here. What you will **NOT** find here is detailed description of how each peripheral operates, an how to use them.

+ [STM32F302xx, STM32F303xx and STM32F313xx Reference Manual](http://www.st.com/web/en/resource/technical/document/reference_manual/DM00043574.pdf): This is a very big and detailed manual of each of the peripherals found in our microcontroller, it explains every register and bit field in great detail. It is the best resource to know what is actually happening on the hardware as we program it. Even when using the peripheral drivers library you will have to refer to this to know hoe things really work. Its very long but it is not supposed to be read, but to be used as a reference while programming.

+ [STM32F3Discovery board schematics](http://www.st.com/st-web-ui/static/active/en/resource/technical/layouts_and_diagrams/schematic_pack/stm32f3discovery_sch.zip): This zip contains a pdf file with all the electronics found on the development board that we use, take a look at it, and at our [Kauil_PCB repository](https://github.com/Robots-de-Rescate/Kauil_PCB) to understand how things are wired up.

+ [STM32 USB-FS-Device development kit's User Manual](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/user_manual/CD00158241.pdf): This is a manual of a library that facilitates the development of USB devices for STM32. It will only be necessary if you'd like to dig deeper on how USB is implemented, want to change or you are debugging the USB communication.
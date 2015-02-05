We have to take the design of the PCB for Kauil, and use what has been proved to work correctly, fix the issues we've had and adapt it to the new robot. The idea is to get a powerful platform which we can modify to add more sensors that can further research on rescue robots.

**People currently working on this**: No one.

### Proposed solution:

We should create a new repository *Xaac_PCB* in which we reuse the design we had for Kauil found on the [Kauil_PCB repository](https://github.com/Robots-de-Rescate/Kauil_PCB). This design has proven to be very functional and usable so far, but we still have to consider the differences between both robots, for instance Xaac has 4 motors all of them with encoders 2 of them which require position control, whereas Kauil had only 2 with encoders but that didn't require any kind of control. This also means differences related to the amount of batteries, Kauil used 2 batteries for the electronics (mainly due to the power consumption of the 2 IP cameras that we should discuss if are still going to be in Xaac), 2 batteries for the motors (one per motor), and one for the computer making a total of 5 batteries, on the other hand Xaac will have 4 for the motors, one for the computer and if we want the two IP cameras then 2 for the electronics this will make a total of 7 batteries which will represent a change in dimensions due to the size of the terminal blocks required to handle wire of the correct AWG.

The speed and position controllers are already available, we will use Sabertooth and Kangaroo boards, but they can be connected in several ways, depending on how they end up being implemented on the STM32 (see the project [Implement low level programming on STM32 for Xaac](Project,-Implement-low-level-programming-on-STM32-for-Xaac)) we have to choose what type of connectors we will have on Xaac's PCB, either two USARTs one for each board or just one for both, as well as encoder connectors or they will be read directly from the same connector using the Kangaroo boards.

The battery measurement circuit can still be almost the same but we won't have the extra inputs we had before because they will be used for the extra batteries. Also the buzzer and stop button can still be left intact so the firmware doesn't have to be modified.

Kauil wasn't designed to have a robotic arm but Xaac on the other hand is, so maybe we should take a look at how the electronics are going to be implemented when the arm becomes a reality, if we are going to use more sabertooth boards, then its important to leave extra USART ports available, in general we think the extra I2C, SPI, USART and ADC connectors on the PCB for Kauil have been a very useful option that should be kept on Xaac.

This design will be very constrained in the space required, not just the specific board layout but the positioning of batteries, controller boards and the wiring btween them we need to have the positions for them very clearly stated so that we can build the robot and knowing everything will fit and we won't have to have boards duct taped to the chassis and them falling in the middle of a competition. 

Finally at the end of Kauil's PCB design process we found out DipTrace's 300 pin limitation is actually a limitation here, and also DipTrace could start charging in any moment and we don't have enough resources to buy licences, so we have to change to a much more reliable software for PCB design in terms of long term availability of files and with less restrictions, this is why we think Xaac's PCB should be designed using [KiCad](http://www.kicad-pcb.org/display/KICAD/KiCad+EDA+Software+Suite), a free and open source software used and developed by people at CERN that has no limitations and will be always available. As before we don't want to depend on external libraries and most components should be available on the repository of Xaac's PCB.

### Skills required:

**Basic electronics:** Not much circuit analysis is required to design the PCB because they are mostly digital signals, analog sections don't need much change from the existing ones.

*PCB design and layout:** You will need to learn how to use a PCB layout software, DipTrace and KiCad have a lot of resources on the web for this. You will need to know how to create new components, a new library, create schematic files and convert them to a PCB file, position components and create labels with ref numbers and values to ease the soldering of the board.

### Relevant repositories, or sections of code

[Kauil_PCB](https://github.com/Robots-de-Rescate/Kauil_PCB): The existing design upon which we should base the work of this project.

### Progress:
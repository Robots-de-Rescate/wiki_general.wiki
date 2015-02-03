Right now the mechanical design of Xaac suffers from some problems related to how the assembly procedure should be done, and also how the transmission for it works, they have to be resolved, and the mechanical design has to be tested so that it can be manufactured and assembled flawlessly.

**People currently working on this**: Luis Atl ([LuisAtl](https://github.com/LuisAtl)).

### Proposed solution:

All assembly parts have to be added to the CATIA design, this includes bolts, nuts, supporting pieces, etcetera, so that the assembly procedure can be tested in software before manufacturing all the pieces. Also the transmission design should be reconsidered, to maybe implement some of the characteristics from the paper [Plasma-RX: Autonomous Rescue robots](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?reload=true&arnumber=4913305) to reduce weight and simplify the transmission design.

Also all the electronics were let at a side when doing the original design, we need to fix this and find appropriate spots for the battery packs (which make them accessible to remove them and change them when charging is required), the 2 [sabertooth](http://www.dimensionengineering.com/products/sabertooth2x60) boards (one of them with a [Kangaroo](http://www.dimensionengineering.com/products/kangaroo) board attached), encoders and the main PCB that will be based upon the one found on Kauil but might need some changes that in the end will make it slightly bigger than the Kauil V2 PCB.

### Skills required:

**CATIA:** All the design of Xaac has been done on CATIA because is the software used in the university for mechanical design.

**Basic physics or mechanics:** Some of the design decisions require some kind of mathematical analysis to be able to take thoughtful and decision based on arguments, anyway people with not so much of this knowledge can make proposals and see the development of the project to learn about it.

### Relevant repositories, or sections of code

[Xaac mechanics repository](https://github.com/Robots-de-Rescate/Xaac_Mechanics): All the files of the mechanical design of Xaac for CATIA can be found on this repository.

### Progress:

First of all, it is important to be aware of the damage that the batteries can cause if they aren't used properly, because the batteries can explode and cause a fire. This batteries should be handled carefully and always have to be supervised when they are being used.


![Figure 1](Batteries/ComputerBattery.png)

This graph represents the discharge tendency of a **11.1v 5000mAh** battery connected to the intel computer that kauil has, this battery is the most critical from all the other batteries because the computer consumes more energy than the motors or the electronics. This graph was obtained from the [mapping test](https://github.com/Robots-de-Rescate/wiki_general/wiki/Testing-the-mapping-capabilities-of-Kauil-while-being-teleoperated) results by making constant measurements on the PC battery while kauil was operating with the necessary ROS nodes to create a map.

As additional information, the graph contains a formula that describes the discharge behaviour of the batteries. This formula could be used for calculating an approximation of the remaining time of the battery connected to the intel computer and prevent damage to the batteries.

For a more detailed information look at the datasheets:  
[Triton2 EQ (charger)](http://manuals.hobbico.com/gpm/gpmm3156-manual.pdf)   
[Onyx Duratrax (Batteries)](http://manuals.hobbico.com/dtx/dtx-onyx-lipo-manual.pdf)  

## How to check the battery status
* **While** a charge, discharge, or cycle is occurring, press BATT TYPE to find the Data View screens.

* **Before or after** a charge, discharge, or cycle, press BATT TYPE and MENU simultaneously to find the Data View screens.

On [Data View screens](Batteries/DataViewScreens.png) turn the dial to navigate trough the different data related to the battery.  

An important data screen is the one that shows the voltages of individual cells, because if each cell has a different value, either the battery should be recharged inmediatly or the battery has a permanent damage. 


## How to charge the batteries 
**Before charging the batteries:** Be sure the batteries needs to be charged by checking the battery status, because the battery life cycle is decreased every time the battery is being charged.

![Figure 2](Batteries/Charger.png)

**1.** Choose an isolated, fireproof area to charge the battery.  
 * Press BATT TYPE to find the “LiPo CHARGE” screen.   
 * Press, then turn the dial to find the capacity value that most closely matches the capacity rating   marked on your battery.    
 * Press the dial to cause battery’s nominal voltage value to flash. Press, then turn the dial to set this voltage to EXACTLY MATCH the nominal voltage rating shown on your pack. Press the dial to confirm this setting.   

**2.** For charging the batteries it is important to have the main power lead, Lipo-safe bag, balancing adapter and the cable for the balancing adapter.

**3.** Make the necessary connections in this order:
 * Connect the balancing jack to the adapter, the red cable will be always to the left.   
 * Connect the battery to the balancing adapter.   
 * Connect the bananas of the main power lead into the charger's banana jacks.   
 * Connect the battery’s main power lead to the adapter connected to the charger’s banana jacks.   

**4.** After the connections where made, proceed to put the battery into the Lipo-safe bag for avoiding fire if the battery is in a critical state.

 * To START CHARGE, press and hold the dial for 2 seconds. The “BATTERY CHECK...” message will show briefly, and then charge will start automatically if the battery is in suitable condition.

 * When finished charging, the screen will show “END” and tones will sound for 10 seconds. The battery should now be ready for use. 

**IMPORTANT:** 
* It is important to supervise al the time the batteries when they are being charged.     
* NEVER allow a battery’s positive and negative leads to accidentally touch each other as a short-circuit condition will result and permanently damage the battery and/or charger.  
* NEVER leave the batteries connected to something if they are not being used. 

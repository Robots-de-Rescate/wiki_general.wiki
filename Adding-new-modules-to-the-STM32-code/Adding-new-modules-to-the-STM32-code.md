A module is some piece of code that has a specific functionality to the system, it consists of a folder with all the source files needed for it inside.

The name of the folder should provide a clear, simple an unambiguous description of the functionality of the source code in it. Inside the folder there must be at least 2 source files (one .c and a .h) with the same name as the folder, this include file should be the only one that needs to be added to the main.c file in order to use the this module.

### Adding a new module using Windows:

The proceadure required to create a new module for the system using Keil is described next:

- Create a folder /Sources with a meaningful name (in this example we will use *newModuleName*).
- Create files named *newModuleName*.c and *newModuleName*.h inside the folder (for the code too compile your *newModuleName*.c must include *newModuleName*.h).
- Right click the target name and click on Manage Project Items:
![Manage Project Items](Adding-new-modules-to-the-STM32-code/AddModule1.jpg)

- Click on the Add new item on the groups column:
![Add new group](Adding-new-modules-to-the-STM32-code/AddModule2.jpg)

- Type the name of the new module:
![Manage Project Items](Adding-new-modules-to-the-STM32-code/AddModule3.jpg)

- Click on the Add files button and select the file *newModuleName*.c that was created before, then click Ok:
![Add files...](Adding-new-modules-to-the-STM32-code/AddModule4.jpg)

- Go to Target preferences:
![Add files...](Adding-new-modules-to-the-STM32-code/AddModule5.jpg)

- Click the button beside Include paths:
![Add files...](Adding-new-modules-to-the-STM32-code/AddModule6.jpg)

- Add a path to the folder *newModuleName*, be sure to check the path is relative and not absolute:
![Add files...](Adding-new-modules-to-the-STM32-code/AddModule7.jpg)

Now write the code for the module and have fun debugging :)

### Adding a new module using Linux:

To add a new module on Linux just create the folder and add the .c and .h files as described in the introduction, the make file will find them and compile and link them automatically. But, because Linux is not the main development platform you have to follow the [windows procedure](https://github.com/Robots-de-Rescate/wiki_general/wiki/Adding-new-modules-to-the-STM32-code#adding-a-new-module-using-windows) using a windows machine or Keil installed through [Wine](https://www.winehq.org/) in order to update the project files, otherwise the rest of the team using windows won't be able to compile nor link your code.


Coding standards
--------------------

These are the main points we think are important for the code to be readable and usable by multiple developers working on it:

- Every module must contain at least a .h and a .c file both with the same name of the module, this will be the main interface for someone trying to use it, an thus it must contain every function that is expected to be usable externally.
- The header file named after the module is expected to contain the prototypes that will be defined in the .c file, as well as a description of its functionality and the arguments it uses.
- The use of global variables is **very** discouraged.

 [1]: http://www.st.com/st-web-ui/static/active/en/resource/technical/document/user_manual/DM00068049.pdf
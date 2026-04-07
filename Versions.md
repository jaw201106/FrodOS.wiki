**Version 0.01**

This contains nothing but "Hello World!" a test that is just made to see if the GRUB bootloader recognized the boot.s and boots into kernel.c

***

**Version 0.02**

This version was a test for keyboard drivers

***

**Version 0.03**

This version was the first version to have a shell. This shell just had three basic commands. these commands are:

-ver: A command that simply checks/tells the user what version it is

-clear: A command that cleared the screen of text

-hi: A command that is just the creators response printed into the shell

***

**Version 0.04**

This version contained changes like a video driver, extra commands, and tests for the memory. Tests and commands are:

-_including 0.03 commands_

-memtest: a command that tested if the memory worked or reacted when this command was used

-testvid: a command that tested if the video driver was active

-help: printed commands that were possible

-reboot: a command that restarted the computer

-halt: stopped the CPU

Version 0.04 with **help** and **version**

<img width="722" height="403" alt="image" src="https://github.com/user-attachments/assets/3bd132de-f45a-4184-b361-74854a4b9b46" />

***
**Version 0.05**

This is a version that tested GDT and IDT tables whilst including commands that tested colors and information about the computer. These commands and tests are:

-_including 0.04 commands_

-meminfo: a command that includes information about the hosts computer

-gdtinfo: a command that gives information about the GDT

-color: a command that changed the color of text (Green is the only color that works)

-Halt: This is a update to the command. It now tells you that the system is halted in red to test the colors

_Version 0.05_ with **color**, **meminfo**, **gdtinfo**, and both the **help command** and **ver** showing the OS

<img width="718" height="391" alt="image" src="https://github.com/user-attachments/assets/aa6ba837-93dc-4c5b-b792-6fdc173b2592" />

***
**Version 0.06**

This is a version that included memory management and more colors for the color command, there is now a way to handle memory (via allocation) through commands. These commands are:

-_Including 0.05 commands_

-alloc: (or allocation) is a command that puts your memory in a specific "area" on the RAM.

-freeall: is a command that takes out the RAM out of its "area."

-color: (usage 0-7) is a command that was improved from 0.05 to now use 7 colors for text.

_Version 0.06_ using **help**, **freeall**, **alloc**, and the **color** command.

<img width="717" height="425" alt="image" src="https://github.com/user-attachments/assets/681c73e2-5a2c-4085-a793-1289345c13ca" />

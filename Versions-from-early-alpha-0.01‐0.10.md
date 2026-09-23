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

***
**Version 0.07**

This is an update that is considered ambitious as it fixed many issues wrong with the versions in the past and added a new filesystem, FAT32, IDT instead of polling, and video.c corrections. There were a 4 total commands added.

-readmbr: this command just was to check if there was a storage device.

-lf: this command stands for _list files_ and it is to show files on the storage device added.

-fd: this command stands for fill directory and its purpose is to switch to another directory on the storage device.

-type: this command just shows the contents of a file.

Version 0.07 using **lf**, **fd**, **type**, **readmbr** in Shell. Since the lack of files, there is nothing to show in the storage device.

<img width="902" height="505" alt="image" src="https://github.com/user-attachments/assets/4c0a5733-4959-45ed-b3da-25daf1e00aa3" />

***
Version 0.08

This is an update that added a command and sound mostly. Here is the command that was added:

-sound: simply plays a beep

Version 0.08 using **sound**

<img width="1076" height="583" alt="image" src="https://github.com/user-attachments/assets/2a8524fb-bfbc-40cf-a255-e217246e9818" />

***

Version 0.09

This was a major update fixing most problems with past updates. This update added two commands and the addition of the timer. These commands were:

-timer: checks the amount of ticks that elapses

-uptime: checks the amount of seconds that elapses

Version 0.09 showing the commands **uptime** and **timer** showing **308 seconds** passing and **31313 ticks** passing.

<img width="1076" height="583" alt="image" src="https://github.com/user-attachments/assets/c645dabd-1873-458f-bf1c-e534e891b50e" />

***

Version 0.10

This was a massive update from the last. It solved one of the major problems with this kernel, although mostly empty, the OS was now capable of getting into Ring 3 and CPU privileges by using the RAM as a filesystem to help create an ELF for the shell and now it's development is going to continue again in a new environment

<img width="719" height="402" alt="Screenshot_20260922_210435" src="https://github.com/user-attachments/assets/36a0c851-2f34-48fd-9f5d-44cb349e0d3b" />

Commands: uhh well really there is nothing except **help**
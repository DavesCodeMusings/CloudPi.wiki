# Hardware Install

## Hardware
Other than the lack of keyboard and monitor, the installation of the Raspberry Pi components is just like any other system.

### Board, Case, and Power
I'm using an official Raspberry Pi case. It's inexpensive and requires no tools. I'm also using an official 5.1V/3A Pi 4 power supply.

### Storage
The microSD is a SanDisk 32G high-endurance. The flash drive is a SanDisk 256G USB3 micro form factor. Be sure to plug it into one of the blue colored USB ports for full USB3 speed.

I'm using separate devices for a couple reasons. 1) Separating OS and data makes recovery easier. 2) I believe the SD card and USB subsystem have separate, independent connections to the CPU. (Unfortunately I cannot remember where I read this.) With separate connections, there should be less bus contention when load get high.

# Operating System Install

Installing the OS is easy using Raspberry Pi Imager software. I only need to chose Raspberry Pi OS Lite from the Raspberry Pi OS (other) category and select my SD card.

The one difference for headless operation is that the boot partition needs to have a file called ssh in order to enable Secure Shell by default. Details on this method of setting up SSH can be found on the [Raspberry Pi document on the Secure Shell](https://www.raspberrypi.org/documentation/remote-access/ssh/README.md).
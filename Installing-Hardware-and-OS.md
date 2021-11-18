# Summary
The first step in the project is to flash a microSD card with the latest version of Raspberry Pi OS Lite and boot the Pi. Again, I'm assuming this isn't your first Pi project and you've probably been through this procedure before. What might be new, however, is the idea of headless server operation (no monitor and keyboard.) Read on for more details.

By the end of this step you will have:
1. Flashed the microSD card with Raspberry Pi OS Lite.
2. Created an empty ssh file in the boot partition for headless operation.
3. Started the Pi, found its IP address and made an SSH connection.

# Hardware Install
Other than the lack of keyboard and monitor, the installation of the Raspberry Pi components is just like any other system. Because of that, I won't go into a lot of detail on the installation of Raspberry Pi OS. If you need help, see the [instructions on the raspberrypi.org website](https://www.raspberrypi.org/documentation/installation/installing-images/) or simply use your favorite search engine to find one of many step-by-step instructional videos.

## Board, Case, Power, and Fan
The Raspberry Pi model I've chosen for this project is a 2G Pi 4. I have also used an older 1G 3B+ with acceptable results, but the Pi 4 is much more responsive and 2G RAM is now standard at the $35 price point.

I'm using an official Raspberry Pi case. It's inexpensive and requires no tools to assemble. I'm also using an official 5.1V/3A Pi 4 power supply.

The Pi 4 can run pretty hot under load, and with all the services I'll be asking it to deliver, I've opted for the official Raspberry Pi heatsink and fan kit. I am using a different pin than the default of GPIO 14. GPIO 14 is the transmit pin of the UART and with the Pi being run in headless mode, there may come a time when I need it to attach an [FTDI cable](https://en.wikipedia.org/wiki/FTDI).

All of my Pi hardware and FTDI cable came from [Adafruit](https://www.adafruit.com/).

## Storage
The microSD is a SanDisk 32G high-endurance. The price is not to much more than a standard class 10 card and I'm hoping the high-endurance label is more than just a marketing ploy. The hard drive is a Seagate 160G SATA salvaged from an old laptop and connected via a [Tripp Lite USB3 to SATA adapter](https://www.tripplite.com/USB-3-0-SuperSpeed-SATA-III-Adapter-Cable-UASP-2-5in-3-5in-SATA-White~U33806NSATAW). Since the Pi 4 has both USB2 and USB3 ports, it's important to plug it into one of the blue colored USB ports to get full USB3 speed.

I'm using separate storage devices for a couple reasons. 1) Separating OS and data makes disaster recovery easier. 2) I believe the SD card and USB subsystem have separate, independent connections to the CPU's PCIe bus. (Unfortunately I cannot remember where I read this.) With separate connections and the separation of OS and data, there should be less bus contention when system load gets high.

> At some point, I will replace the spinning drive with a NAS-rated SSD, but for now I'm opting to keep the price down.

# Operating System Install
Installing the OS is easy using [Raspberry Pi Imager](https://www.raspberrypi.org/software/) software. There's even a [blog post about it](https://www.raspberrypi.org/blog/raspberry-pi-imager-imaging-utility/) that gives as much detail as you'll need to get started.

## OS Flash
After launching Raspberry Pi Imager, I only need to chose Raspberry Pi OS Lite from the Raspberry Pi OS (other) category and select my SD card. Flashing, verification, and ejecting the card are all automatic.

## Headless Operation
The one difference for headless operation is that the boot partition needs to have a file called ssh in order to enable Secure Shell by default. Details on this method of setting up SSH can be found on the [Raspberry Pi document on the Secure Shell](https://www.raspberrypi.org/documentation/remote-access/ssh/README.md).

Setting up a serial console can also be helpful when running a headless server, if you have the required cable. Adafruit has a good article on [how to enable the serial console](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-5-using-a-console-cable/enabling-serial-console) and they'd be happy to sell you the cable as well.

> Newer versions of Raspberry Pi Imager come with an advanced settings menu where SSH can be enabled along with other things. Press CTRL+SHIFT+X anytime before clicking Write to access it.

# Power up
After everything's configured, insert the SD card into the Pi and power up. Use your internet router's management interface to determine the DHCP address assigned to the Raspberry Pi. If your router does not have that capability, [Angry IP Scanner](https://angryip.org/download/) is a good tool for scanning network devices.

However you choose to search, the hostname will most likely appear as 'raspberrypi.local'. Once you find the IP, use an SSH client like [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) or [Windows Terminal](https://www.microsoft.com/en-us/p/windows-terminal) to log in.

# Next Steps
Once the Pi is up and running, it's ready for [Installing Ansible and system updates](Installing-Ansible-and-System-Updates).
# Summary
This step mounts a drive with an ext4 filesystem on /opt/docker to hold persistent data for Docker containers. You'll want to take care of this task before installing Docker and Portainer. If you haven't [installed Ansible](Installing-Ansible-and-System-Updates) yet, that's okay. These steps are all manual. When it comes to destroying disk partitions, I'm not quite brave enough to do it automatically.

The alternative to using a separate drive is to simply leave everything on the microSD card. With capacities always increasing, it's entirely possible to get about the same amount of space from a single device. Or, you can also use a USB flash drive, but they generally don't hold up well to a high number of write operations typical with a home server running 24/7. A 2.5-inch SSD or spinning disk with a SATA to USB3 adapter is a better option for longevity.

By the end of this step you will have:
1. Repartitioned the external drive, preparing it for a Linux filesystem.
1. Understood the idea behind partition alignment and 4MB boundaries.
1. Created an ext4 filesystem on the external drive.
1. Mounted the external drive using its partition UUID so the extra space is available under /opt/docker.

# Why Separate Storage?
The filesystems in containerized applications are separate from the Raspberry Pi filesystem. When the container shuts down, those files are lost. For most containers, this is fine. However there are some files, like configuration data or user created documents that should not get destroyed when the container stops. These are called [persistent data](https://docs.docker.com/get-started/05_persisting_data/) and are kept intact by mapping files or directories onto the Raspberry Pi's filesystem for safekeeping.

Since one of the containerized apps in this project is Nextcloud, a large majority of those persistent files mentioned in the summary will be documents and pictures and such, synchronized from client devices. Even with a handful of clients, the potential demand for disk space will be high. Because of that, an external drive will be used to maximize the space available.

Besides the large amount of space required, having separate storage can be a big advantage in disaster recovery situations. If the microSD card becomes corrupted for any reason, only the OS needs to be rebuilt. So long as the external drive was not damaged, all of the data (like user's Nextcloud files) will be intact. Having a separate storage device is not a substitute for regular backups, it just speeds the process of getting back to a running state after the failure of a microSD card.

# Inserting and Identifying the External Drive
The first step is to plug the hard drive into the SATA side of the USB to SATA adapter cable plug the USB side into the Raspberry Pi. Be sure to plug it into one of the blue USB3 ports. This will ensure the best performance. To make things easier, don't plug in any other storage devices at this time. Only the external drive intended for /opt/docker should be plugged in.

The next step is to identify the drive. For that, use the command `sudo parted -l`. You should see output like the following:
```
pi@raspberrypi:~ $ sudo parted -l
Model: ST916031 0AS (scsi)
Disk /dev/sda: 160GB
Sector size (logical/physical): 512B/4096B
Partition Table: msdos
...
```

>There will be partition information for the microSD card as well, but it has been truncated from the sample output.

The important things to note are the first two lines with Model and Disk. The model name and size should match what you plugged in, otherwise something is wrong. If it's not what you expect, stop and figure out what's wrong before going any further.

If everything is as expected, make note of the device node name on line two: `/dev/sda` This should be /dev/sda, because there are no other USB storage devices plugged into the Pi (the microSD appears as /dev/mmcblk0). If /dev/sda is not shown, stop and figure out what's wrong before going any further.

# Destroying the Existing FAT Partition
Drives may come pre-formatted with a DOS/Windows style FAT32 or NTFS partition scheme and filesystem. A FAT32 filesystem has no concept of file permissions and NTFS is not native to Linux, so it's not suitable for use as /opt/docker. The drive needs to be re-formatted with a more Linux-friendly setup. 

If everything checked out with identifying the drive in the previous step, you can now use `parted` interactively to destroy the DOS/Windows partition. If the word 'destroy' didn't tip you off, this is an irreversible operation. All existing data on the drive will be lost. Be sure you have the correct device inserted.

Use the command `sudo parted /dev/sda` to get started with the parted partition tool. You should see a welcome message and a prompt like the one below.
```
pi@raspberrypi:~ $ sudo parted /dev/sda
GNU Parted 3.2
Using /dev/sda
Welcome to GNU Parted! Type 'help' to view a list of commands.
(parted)
```

Use the parted command `unit MB` followed by `print free` to show free space statistics for the drive. This provides one more chance to ensure it's the correct drive. The size of partition number 1 should match the capacity of the external drive you plugged in. The filesystem should be listed as FAT32 or exFAT. If not, stop and figure out what's wrong before going any further.

If everything checks out, the parted command `rm 1` will delete the partition. It will execute the operation right away. Any data will be lost. Use the `print free` command and you should see one big empty flash drive.

# Creating a Linux Partition
While still in parted, use the command `mkpart primary ext4 4MiB -1s` to reserve all of the now empty flash drive space for a Linux partition. Use `print free` again to verify this. The last few lines should look like the example below.
```
Number  Start   End       Size      Type     File system  Flags
        0.03MB  4.19MB    4.16MB             Free Space
 1      4.19MB  160042MB  160038MB  primary  ext4
```

> You can create up to four partitions under an MSDOS partition scheme and even more under GPT partitions. If you have a high capacity drive, you may want to create multiple partitions -- perhaps one for /opt/docker and another to store movies and music.

If everything looks good, leave parted with the `quit` command.

> ## A Note About Partition Alignment
> Notice the parted command `mkpart primary ext4 4MiB -1s` and specifically the inclusion of 4MiB. This exists to ensure a 4MB partition alignment and is more important for solid-state drives than spinning drives. Search the web for [Linux partition alignment](https://duckduckgo.com/?q=Linux+partition+alignment) and you will find many discussions on the proper starting position for solid-state drives. Some recommend starting on a 1 Megabyte boundary while others suggest a 4 Megabyte boundary.
>
> It should be noted, the 4MB alignment proponents suggest this as a way to deal with "cheap" solid-state drives, implying it may not be strictly necessary for all flash drives or SSDs. In addition, some of these discussions stem from the early days of solid-state storage and are over ten years old.
>
> I don't know if the argument for 4MB partition alignment is still valid, but the alternative would be a 1MB alignment. With only 3MB lost by choosing a 4MB alignment, it would seem the choice of 4MB does no real harm and could potentially do good things for drive performance and longevity. It's also interesting to note the Raspberry Pi OS microSD card partitions fall on 4MB partition boundaries. So perhaps there is still some need for it, even now.
>

# Creating an ext4 Filesystem
After creating the proper partition scheme, creating a filesystem is simple. I'm using the ext4 filesystem. You may have noticed it is the same one used by the Raspberry Pi OS root partition.

The command is simply `sudo mkfs.ext4 /dev/sda1` to create it. Depending on the size of the drive it can take a little while to finish.

When it's done, run a filesystem check on it with the command `fsck /dev/sda1` and look for /dev/sda1: clean in the output.

# Editing /etc/fstab
To ensure the new filesystem gets mounted on the directory /opt/docker every time the system starts up, it needs to be put into /etc/fstab. looking at /etc/fstab on the Raspberry Pi, you;ll notice there is no mention of /dev/sda or /dev/mccblk0. Instead everything is referred to by PARTUUID, or partition universally unique identifier.

Finding the PARTUUID for a device is as easy as running the command `lsblk -dno PARTUUID /dev/sda1`
> Yes, there is a fair amount of sarcasm in that statement. I had to search high and low to find that command, eventually discovering it on an ArchLinux discussion forum. So kudos to that project for sharing the knowledge.

Once the PARTUUID is known, creating a new entry is a matter of using the existing entries as a guide and adjusting a few parameters. In the end, the new line in /etc/fstab should look like the one below. Obviously, you'll need to adjust the UUID to match the output given by the `lsblk` command.
```
PARTUUID=1234abcd-01 /opt/docker      ext4    defaults,noatime  0       2
```

# Mounting the new Filesystem on /opt/docker
The hard part is over. Now all that remains is to create the /opt/docker directory with `sudo mkdir /opt/docker` and use the command `sudo mount /opt/docker` to attach the filesystem.

Check to make sure everything went as planned by first issuing the command `df -h`. You should see a line similar to the one below. Take note of the size. It should be slightly less than the advertised capacity of the external drive. For example, my 160G drive appears as 147G with 144G available.
```
/dev/sda1       147G   61M  144G   1% /opt/docker
```

# Next Steps
Now that there's plenty of available space for Nextcloud and the persistent data of any future containers you might want to run, you can move on to the section for [installing Docker and Portainer](Installing-Docker-and-Portainer).

# Summary
In this step, two alternatives to cloud-based file storage are explored: FTP and SMB/CIFS (a.k.a. Samba). Each has its own Ansible playbook to run the container. See [run-proftpd-docker.yml](https://github.com/DavesCodeMusings/CloudPi/blob/main/run-proftpd-docker.yml) and [run-samba-docker.yml](https://github.com/DavesCodeMusings/CloudPi/blob/main/run-samba-docker.yml) for details.

# Why Not Cloud Storage?
Cloud technology has its advantages, but sometimes it's nice to have a simple shared drive that can be mapped onto a workstation as a drive letter. Not everything has to be secured, replicated, and version controlled. Commonly used scripts and utilities are good candidates for this type of simple file sharing.

In some cases, a read-only collection of files served over anonymous FTP is useful as well. As a low overhead protocol, FTP is a good way to transfer large amounts of media files like collections of pictures, movies, and music.

# About the Containers
[Search for davescodemusings at Docker Hub](https://hub.docker.com/search?q=davescodemusings&type=image) and you will find two containers I have built to provide simple, anonymous file transfer for Docker on Raspberry Pi.

Both containers, samba-anon and proftpd-anon, are set up as stateless, meaning you don't need to provide a configuration file. All you need to do when running them is to bind-mount a volume to the location of the files. For proftpd-anon, the directory is /srv/ftp. for samba-anon it is /srv/public and /srv/shared.

The samba-anon container has two shares, with 'public' being read-only and 'shared' being read-write. This is share level access control. Further restriction is always possible using the filesystem permissions. Even though 'shared' is read-write, the files in /srv/shared can have more restrictive permissions. The user's access will be determined by the more restrictive of the two.

# Accessing the Files
The files served by proftd-anon can be access with any FTP client. Windows also provides a 'Map Network Place' option that makes FTP sites available in file explorer windows. Other operating systems probably do the same.

Accessing files served by samba-anon will vary depending on the operating system and how it handles SMB/CIFS shares. For Windows, simply open a file explorer window and type `\\raspberrypi.home` in the address bar to get a share list. (Substitute the actual DNS name for you Raspberry Pi or use its IP address if you have not set up DNS.

 
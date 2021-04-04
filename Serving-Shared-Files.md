# Summary
In this step, two alternatives to cloud-based file storage are explored: FTP and SMB/CIFS (a.k.a. Samba). Each has its own Ansible playbook to run the container. See [run-proftpd-docker.yml](https://github.com/DavesCodeMusings/CloudPi/blob/main/run-proftpd-docker.yml) and [run-samba-docker.yml](https://github.com/DavesCodeMusings/CloudPi/blob/main/run-samba-docker.yml) for details.

# Why Shared Files When There's Cloud Storage?
Cloud technology has its advantages, but sometimes it's nice to have a simple shared drive that can be mapped onto a workstation as a drive letter. Not everything has to be secured and version controlled. Commonly used scripts and utilities are good candidates for this type of file sharing.

In some cases, a read-only collection of files served over anonymous FTP is useful as well. As a low overhead protocol, FTP is a good way to transfer large media files like collections of pictures, movies, and music.

# About the Containers
[Search for davescodemusings at Docker Hub](https://hub.docker.com/search?q=davescodemusings&type=image) and you will find two containers I have built to provide simple, anonymous file transfer for Docker on Raspberry Pi.

Both containers, samba-anon and proftpd-anon, are set up as stateless, meaning you don't need to provide a configuration file. All you need to do when running them is to bind-mount a volume to the location of the files. For proftpd-anon, the directory is /srv/ftp. for samba-anon it is /srv/public and /srv/shared.

The samba-anon container has two shares, with 'public' being read-only and 'shared' being read-write. This is share level access control. Further restriction is always possible using the filesystem permissions. Even though 'shared' is read-write, the files in /srv/shared can have more restrictive permissions. The user's access will be determined by the more restrictive of the two.
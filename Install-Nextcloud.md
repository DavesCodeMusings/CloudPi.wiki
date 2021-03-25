# Why Nextcloud?
My main reason for building the Raspberry Pi cloud is to have file hosting and synchronization. For many years I had been using Samba on a Raspberry Pi. But poor support by Apple products and the rise of products like Dropbox and One Drive have made me seek out something more robust. Automatic file syncing, apps for Android and iOS, and a Docker containerized version are all important. This along with a Nextcloud's long presence in the market is what made me decide to use it.

# Before Installing Nextcloud
Of course, there's an [Ansible playbook to install Nextcloud](https://github.com/DavesCodeMusings/CloudPi/blob/main/run-nextcloud-docker.yml), but it's important to know what's going on under the layers of automation.

Nextcloud is a web-based application. Nearly every aspect of interest to a system administrator is going to be in the /var/www/html directory. This includes the files users store along with the SQLite database Nextcloud uses. Of course, this directory exists only in the container. To make it available on the Raspberry Pi host, it is bind mounted to /opt/docker/nextcloud/html. this means anything written to /var/www/html by the Nextcloud app ends up inside /opt/docker/nextcloud/html.

There is a potential for a large amount of data to end up being stored in Nextcloud. And for this reason, it's important to have plenty of space in /opt/docker/nextcloud. That is why the USB flash drive was mounted on /opt/docker during the installation of Docker Community Edition. If you skipped that step previously, go back and do it now. Otherwise, you risk running out of space.

# A Note About SQLite
The Nextcloud docs recommend against using SQLite for anything but test installs and very small installations. I am considering my home install to fall into the latter category. If performance degrades over time I may reconsider, but for now the simplicity of using SQLite is undeniable. As such, I have included the SQLite3 management tool as part of the Ansible playbook. 

# Installing Nextcloud
Getting the container running is as easy as running [the Ansible playbook](https://github.com/DavesCodeMusings/CloudPi/blob/main/run-nextcloud-docker.yml). After that, launch a web browser and go to the IP address of the machine on port 8080. [Official instructions](https://nextcloud.com/athome/) can be found on Nextcloud's web site.

Don't forget the Windows OS, Android, and iOS client apps that allow seamless synchronization of data across devices.

# Next Steps

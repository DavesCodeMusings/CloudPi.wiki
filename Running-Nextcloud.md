# Summary
In this step, Nextcloud is started up in a Docker container so you can start syncing personal files between devices. Before attempting installation, you should have completed the step for [Installing Docker and Portainer](Installing-Docker-and-Portainer).

If you came here for the Docker stuff and don't care about file syncing, you might want to look at the step for [Serving Shared Files](Serving-Shared-Files) to create a simple old-school shared drive with Samba running as a Docker container. "Your cloud, your rules," as they say.

By the end of this step you will have:
1. Started the Nextcloud container using the Ansible playbook [run-nextcloud-docker.yml](https://github.com/DavesCodeMusings/CloudPi/blob/main/run-nextcloud-docker.yml)
1. Configured a Nextcloud administrator account and selected the SQLite database backend.
1. Understood where synchronized files and other configuration settings are stored in the Raspberry Pi filesystem.
1. Learned what to do in the case of an 'Access through untrusted domain' message.

# Why Nextcloud?
My main reason for building the Raspberry Pi cloud is to have file hosting and synchronization. For many years I had been using [Samba](https://en.wikipedia.org/wiki/Samba_(software)) file sharing on a Raspberry Pi. But poor support by mobile devices and the rise of products like Dropbox and One Drive have made me seek out something more robust. Automatic file syncing, apps for Android and iOS, and a Docker containerized version are all important. This, along with a Nextcloud's long presence in the market, is what made me decide to use it for my cloud.

# Before Running Nextcloud
Of course, there's an [Ansible playbook to install Nextcloud](https://github.com/DavesCodeMusings/CloudPi/blob/main/run-nextcloud-docker.yml), but it's important to know what's going on under the layers of automation.

Nextcloud is a web-based application. Nearly every aspect of interest to a system administrator is going to be in the /var/www/html directory. This includes the files users store along with the SQLite database Nextcloud uses. However, this directory exists only in the container. To make it available on the Raspberry Pi host, it is bind mounted to /opt/docker/nextcloud/html. this means anything written to /var/www/html by the Nextcloud app ends up residing in /opt/docker/nextcloud/html on the Raspberry Pi.

When users start syncing files, there is a potential for a large amount of data to end up being stored in Nextcloud. And for this reason, it's important to have plenty of space in /opt/docker/nextcloud. That's why the USB flash drive was mounted on /opt/docker before the installation of Docker Community Edition. If you skipped [that step](Preparing-a-USB-Flashdrive-for--opt-docker) previously, go back and do it now. Otherwise, you risk running out of space as you sync more and more files to your cloud.

> ## A Note About SQLite
> The Nextcloud docs caution against using SQLite for anything but "minimal and development instances". For now, I am considering that my home install falls into the minimal category. If performance degrades over time I may reconsider, but for now the simplicity of using SQLite is undeniable. As such, I have included installation of the SQLite3 command-line client as part of the Ansible playbook. It's doubtful that you'll need it for day to day operations, but it is fun to "peek under the hood" and look at the database structure sometimes. 

# Running Nextcloud
Getting the container running is as easy as running the [Ansible playbook](https://github.com/DavesCodeMusings/CloudPi/blob/main/run-nextcloud-docker.yml). The [Nextcloud installation instructions](https://docs.nextcloud.com/server/21/admin_manual/installation/installation_wizard.html) provide the details for getting the system configured.

One important thing to note is the section of the document's discussion of trusted domains. If you access Nextcloud by IP address to do the initial configuration and then later try to access it using its domain name, it will block you with a page with a heading of 'Access through untrusted domain'. Further down the page it mentions editing a config.php file to fix the problem. You will find config.php under the Raspberry Pi's /opt/docker/nextcloud/html/config directory.

Don't forget the [Windows OS, Android, and iOS client apps](https://nextcloud.com/install/) that allow seamless synchronization of files across devices.

# Next Steps
If all you want is a way to sync files between devices on your network, you can stop here and start exploring Nextcloud. Configure some users, set up the client apps, and you're done. If you want to continue, there's home automation ahead. But first, there are some [infrastructure enhancements](Reviewing-Infrastructure-Enhancements) will help provide a more enjoyable user experience.

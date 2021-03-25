This step installs Docker and optionally mounts a separate USB flash drive to use for Docker's persistent storage. You should have already completed the [Ansible Installation and System Updates](Ansible-Installation-and-System-Updates) step. But if not, make sure to go back and do that first.
 
# Why Docker?
A Docker container is a bit like a virtual machine, but it's a virtual machine without its own kernel. It shares the kernel with the underlying operating system. In the case of the Raspberry Pi OS, it's Linux running on ARM-based hardware.

The best part about Docker containers is that there are thousands of pre-built ones available at [Docker Hub](https://hub.docker.com). Just pull one down, do a little configuration, and go. And with Ansible, the configuration steps can be automated as well, making bringing up a new application a one command operation.

# Before Installing Docker
Docker containers do not retain data when they are shut down. For this reason, there is a provision to use Docker volumes or bind mounts to hold a persistent copy of important files. All of the Ansible playbooks for Docker containers are configured to use a directory under /opt/docker/ to store their persistent files (for example, /opt/docker/nextcloud/ for the Nextcloud files.) Therefore, it's important that /opt/docker have as much space as possible.

I am using the USB flash drive for this purpose. I create a filesystem and mount it on /opt/docker. I could certainly run everything from the microSD card, but for more space and to accommodate separating OS files from data files, I've chosen to use the USB drive mounted on /opt/docker.

There are [several web sites](https://duckduckgo.com/?q=mounting+filesystems+linux) that can assist you with this task if you need help.

# Docker Community Edition
Installation of Docker is done by running the Ansible playbook called [install-docker.yml](https://github.com/DavesCodeMusings/CloudPi/blob/main/install-docker.yml)

Not only does the playbook install Docker. It also configures the apt repository to use the official repository for Docker Community Edition. It installs the Docker python module as well as a collection from Ansible Galaxy to allow managing Docker containers with Ansible.

# Portainer Community Edition
To test Docker and to provide a handy web front end for Docker management, I have created an Ansible playbook called [run-portainer-docker.yml](https://github.com/DavesCodeMusings/CloudPi/blob/main/run-portainer-docker.yml). This playbook takes all the hard work out of setting up and configuring the container.

Run it on the Raspberry Pi, wait a bit, and open a web browser for the IP address of your Raspberry Pi on port 9000. (e.g. http://192.168.0.42:9000) If all goes well, Portainer will load and ask you to set up a password.

# Next Steps
Explore Portainer on your own or check out [the docs on their web site](https://documentation.portainer.io/). 

When you're comfortable with Docker and Portainer, it's time to [install Nextcloud](Install-Nextcloud)
# Summary
This step installs Docker and a containerized version of Portainer for web-based management. You should have already completed the [Preparing a USB Flashdrive for /opt/docker](Preparing-a-USB-Flashdrive-for--opt-docker) and [Ansible Installation and System Updates](Ansible-Installation-and-System-Updates) steps. If not, make sure to go back and do that first.

By the end of this step you will have:
1. Installed Docker Community Edition using the provided [install-docker.yml](https://github.com/DavesCodeMusings/CloudPi/blob/main/install-docker.yml) Ansible playbook.
1. Understood how adding user accounts to the docker group will eliminate having to type sudo all the time with docker commands.
1. Started the Portainer Community Edition container using its Ansible playbook [run-portainer-docker.yml](https://github.com/DavesCodeMusings/CloudPi/blob/main/run-portainer-docker.yml).
 
# Why Docker?
A Docker container is a bit like a virtual machine, but it's a virtual machine without its own kernel. It shares the kernel with the underlying operating system. In the case of the Raspberry Pi OS, it's Linux running on ARM-based hardware.

The best part about Docker containers is that there are thousands of pre-built ones available at [Docker Hub](https://hub.docker.com). Just pull one down, do a little configuration, and go. And with Ansible, the configuration steps can be automated as well, making bringing up a new application a one command operation.

> There are other tools to automate Docker container management tasks, however Ansible can do the job and not require you to spend time learning another tool.

# Docker Community Edition
Installation of Docker is done by running the Ansible playbook called [install-docker.yml](https://github.com/DavesCodeMusings/CloudPi/blob/main/install-docker.yml) Just download the file to the Pi or copy the contents from the web into a text file. Then run the playbook with the command, `ansible-playbook install-docker.yml`.

Not only does the playbook install Docker. It also configures the apt repository to use the official repository for Docker Community Edition. It installs the Docker python module as well as a collection from Ansible Galaxy to allow managing Docker containers with Ansible.

> ## A note about the docker group
> Any users running docker commands from command prompt will need to use sudo unless they are in the docker group. The Ansible playbook takes care of adding the pi user to the docker group, though you will need to log out and back in for the changes to take effect. Any other users will need to be added to the group manually or preface all docker commands with sudo.
 
# Portainer Community Edition
To test Docker and to provide a handy web front end for Docker management, I have created an Ansible playbook called [run-portainer-docker.yml](https://github.com/DavesCodeMusings/CloudPi/blob/main/run-portainer-docker.yml) that you can copy and use to set up and configure the container.

Run it on the Raspberry Pi with the command `ansible-playbook run-portainer-docker.yml`, wait a bit, and open a web browser for the IP address of your Raspberry Pi on port 9000. (e.g. http://192.168.0.42:9000) If all goes well, Portainer will load and ask you to set up a password.

Explore Portainer on your own or check out [the docs on their web site](https://documentation.portainer.io/).

> ## A note about Portainer administration
> All of the other Ansible playbooks for running Docker containers feature a Docker label that looks like this: `io.portainer.accesscontrol.teams: "Portainer Admins"`. This label tells Portainer that a group named 'Portainer Admins' should be given ownership of the container. Creating a group in Portainer named 'Portainer Admins' and giving them access to the Docker endpoint will let anyone in that group control the container as if they were logged in as the Admin user. This has the advantage of not having a shared account and password for Portainer administration tasks.

# Next Steps
When you're comfortable with Docker and Portainer, it's time to [install Nextcloud](Install-Nextcloud)
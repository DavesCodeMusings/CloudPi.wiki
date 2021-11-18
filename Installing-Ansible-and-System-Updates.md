# Summary
At this stage of the project, Ansible will be installed so the remaining installation can be automated with Ansible playbooks. If you haven't gotten your Raspberry Pi OS installed and the Pi booted up in headless server mode yet, be sure to visit [Installing Hardware and OS](Installing-Hardware-and-OS) to do that first.

By the end of this step, you will have:
1. Installed an up-to-date version of Ansible from Python Pip using the [install-ansible.sh](https://github.com/DavesCodeMusings/CloudPi/blob/main/install-ansible.sh) shell script.
1. Upgraded the operating system software to the latest available patch levels with the [upgrade-system.yml](https://github.com/DavesCodeMusings/CloudPi/blob/main/upgrade-system.yml) Ansible playbook.

# Why Ansible?
With the exception of Ansible itself, I'm using Ansible to install and configure nearly every component the system. I'm doing this for a few reasons.
* Using automated installs sure beats typing a bunch of shell commands.
* Writing an Ansible playbook isn't much more effort than writing a shell script.
* You came here to build a Raspberry Pi cloud server, not learn how to type 'apt install' and 'docker run'.

# Installing Ansible
Ansible is available as an apt package. But, at the time of writing, the apt package version is 2.7. Version 2.9 is available has some advanced features needed for Docker containers and is available from Python pip. This involves using apt to install pip3 and pip3 to install Ansible.

For this task, I have created a shell script called [install-ansible.sh](https://github.com/DavesCodeMusings/CloudPi/blob/main/install-ansible.sh). Simply download it or copy the contents into a file called install-ansible.sh. Make sure to set the execute bit with the command `chmod +x install-ansible.sh` and run the script with `./install-ansible.sh`. Installation is completely automatic.

> There are a few ways you can download the Ansible installation script and subsequent playbooks. Visit [the Cloud Pi GitHub repository](https://github.com/DavesCodeMusings/CloudPi) and open each file, copying and pasting the contents locally as you need it. You can also use the green Code button to download the entire archive in one zip file. For advanced users, you can clone the repository to your Pi. Everything is text-based, so any of these methods will work.

# Testing Ansible with System Updates
It's good practice to update the Raspberry Pi OS before getting started with installing anything else. The update is done with an Ansible playbook called [upgrade-system.yml](https://github.com/DavesCodeMusings/CloudPi/blob/main/upgrade-system.yml)

Download the file and run it with the command `ansible-playbook upgrade-system.yml`

If all goes well, it will do the same as if you had typed `sudo apt-get update`, followed by `sudo apt-get upgrade`. It's a simple example, but it proves Ansible is properly installed and working.

>## Note
>Upgrading can take a while when running it the first time. Patience is the key.

# Next Steps
Regular upgrades ensure the system is current and secure. Keep the playbook handy and run it periodically.

With updates done, it's time to start the cloud journey by [preparing a drive](Preparing-a-drive-for--opt-docker) for Docker's persistent data.
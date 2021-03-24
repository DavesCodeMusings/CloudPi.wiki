# Why Ansible?
With the exception of Ansible itself, I'm using Ansible to install and configure nearly every component the system. I'm doing this for a few reasons.
1. Using automated installs sure beats typing a bunch of shell commands.
1. Writing an Ansible playbook isn't much more effort than writing a shell script.
1. You came here to build a Raspberry Pi cloud server, not learn how to type 'apt install'.

# Installing Ansible
Ansible is available as an apt package. But, at the time of writing, the apt package version is 2.7. Version 2.9 is available has some advanced features needed for Docker containers and is available from Python pip. This involves using apt to install pip3 and pip3 to install Ansible.

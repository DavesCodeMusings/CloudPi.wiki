# Why Docker?
A Docker container is a bit like a virtual machine, but it's a virtual machine without its own kernel. It shares the kernel with the underlying operating system. In the case of the Raspberry Pi OS, it's Linux running on ARM-based hardware.

The best part about Docker containers is that there are thousands of pre-built ones available at [Docker Hub](https://hub.docker.com). Just pull one down, do a little configuration, and go. And with Ansible, the configuration steps can be automated as well, making bringing up a new application a one command operation.

# Installing Docker
Installation is done by running the Ansible playbook called [install-docker.yml](https://github.com/DavesCodeMusings/CloudPi/blob/main/install-docker.yml)
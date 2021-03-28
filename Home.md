# Cloud Pi

## Summary

Cloud Pi is my attempt to have cloud-like services in my home without spending a lot of money in install it or a lot of time maintaining it.

My primary goal is to provide file hosting and automatic synchronization, similar to Dropbox or One Drive. I'm also hoping the few Apple devices on my network will integrate as well, since they refuse to do traditional CIFS/SMB file sharing with Samba.

Secondary goals include a Home Assistant home automation system. I would like to have this running as a Docker container, rather than as a dedicated stand-alone piece of hardware. Along with Home Assistant, I want a message queuing server (MQTT) to integrate with Internet of Things (IoT) devices that support it. A containerized version of Node Red will be installed as well to enable more complex automation than Home Assistant supports out of the box.

## Hardware and Software

The system is comprised of a Raspberry Pi model 4 running Raspberry Pi OS Lite on a microSD. There is also a USB flash drive for data storage. The network connections is hardwired. (Wireless operation may be possible, it's just not not something I'm attempting, so it won't be in this wiki.)

All other software is free / libre / open-source and most of it comes from Docker Hub or Debian apt repositories.

## Getting Started

I'm going to assume that this isn't your first Raspberry Pi project and you know enough about Ethernet and TCP/IP to administer a small home network. If you've got the skills and this sounds like something you'd like to do, head on over to the [hardware and OS install page](Hardware-and-OS-Install) page get started.

## Order of Steps
1. [Hardware and OS Install](Hardware-and-OS-Install)
1. [Ansible Installation and System Updates](Ansible-Installation-and-System-Updates)
1. [Preparing a USB Flash Drive for /opt/docker](Preparing-a-USB-Flashdrive-for--opt-docker)
1. [Installing Docker and Portainer](Installing-Docker-and-Portainer)
1. [Install Nextcloud](Install-Nextcloud)
1. [Infrastructure Enhancements](Infrastructure-Enhancements)
1. [Static IP and Custom Hostname](Static-IP-and-Custom-Hostname)
1. [Serving DNS Requests](Serving-DNS-Requests)
1. [Redirecting DNS Names to TCP Ports](Redirecting-DNS-Names-to-TCP-Ports)
1. [Serving DHCP Requests](Serving-DHCP-Requests)

...
## Summary
This article covers the steps for using a second Raspberry Pi to host a few network services and a storage device for backups.

## Why a Second Pi?
The more you rely on your home server, the more you'll find that it's good to have another copy of the data on it in case disaster strikes. It's also good to have a second set of network services like DNS and LDAP.

## Repurposing Old Hardware
You may have an older Pi that's not up to the task of running multiple applications like the Pi 4 can, but is still working. That type of hardware is a good candidate for a secondary system. The examples in this article use a Raspberry Pi 2.

## Building the Basic System
The instructions here assume you've already built a system on a Pi 4. The secondary system uses the same procedure, but since it's not hosting any applications in Docker containers, several steps can be skipped.

1. [Install Hardware and OS](https://davescodemusings.github.io/CloudPi/install-hardware-os.html)
2. [Install Ansible](https://davescodemusings.github.io/CloudPi/install-ansible-and-system-updates.html)
3. [Configure Static Network Parameters](https://davescodemusings.github.io/CloudPi/configure-static-network-params.html)

## Configure Certificates

TODO: copy home_CA.crt and home.crt. Issue host certificate.

## Install Cockpit

## Configure a Volume for Backups

First, [Provision Stroage](https://davescodemusings.github.io/CloudPi/provision-storage.html) Then recreate logical drives for a backup volume.

TODO

## Configure Secondary DNS

TODO

## Configure LDAP Replica

TODO


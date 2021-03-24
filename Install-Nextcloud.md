# Why Nextcloud?
My main reason for building the Raspberry Pi cloud is to have file hosting and synchronization. For many years I had been using Samba on a Raspberry Pi. But poor support by Apple products and the rise of products like Dropbox and One Drive have made me seek out something more robust. Automatic file syncing, apps for Android and iOS, and a Docker containerized version are all important. This along with a Nextcloud's long presence in the market is what made me decide to use it.

# Installing Nextcloud
Of course, there's an [Ansible playbook to install Nextcloud](https://github.com/DavesCodeMusings/CloudPi/blob/main/run-nextcloud-docker.yml), but it's important to know what's going on under the layers of automation.
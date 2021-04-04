# Summary
In this step, the home automation application Home Assistant is installed in a Docker container. The Docker container of Home Assistant has only the bare essential of the application. Additional functionality can be added in later steps with containerized versions of Mosquitto MQTT and Node Red.

Before attempting this step, you should have completed the steps for [Installing Docker and Portainer](Installing-Docker-and-Portainer) and optionally, [Preparing a USB Flashdrive for /opt/docker](https://github.com/DavesCodeMusings/CloudPi/wiki/Preparing-a-USB-Flashdrive-for--opt-docker)

By the end of this step you will have:
  Started Home Assistant in a Docker container.

# Container vs. Appliance
If you are familiar with Home Assistant's Raspberry Pi appliance, the image that is written directly to a flash drive, Home Assistant running in a Docker container may feel like it's lacking in features. For example, there's no supervisor or add-ons store.

This is not a shortcoming so much as it is by design. Supervisor is not needed because Docker and Portainer take on that role now. Add-ons from the store are available from hub.docker.com. Configuration files can be edited directly in the bind-mounted directory or remotely using using Visual Studio Code's 'Visual Studio Code Remote - SSH' extension.


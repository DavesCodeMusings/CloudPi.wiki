# Summary
In this step, the home automation application Home Assistant is installed in a Docker container. The Docker container of Home Assistant has only the bare essential of the application. Additional functionality can be added in later steps with containerized versions of Mosquitto MQTT and Node Red.

Home Assistant is not part of the original intent of running a personal, on-site cloud. It is simply provided as an example of what more can be done now that the Raspberry Pi is configured to run Docker containers and all of the other infrastructure services. 

Before attempting this step, you should have completed the steps for [Installing Docker and Portainer](Installing-Docker-and-Portainer) and optionally, [Preparing a USB Flashdrive for /opt/docker](https://github.com/DavesCodeMusings/CloudPi/wiki/Preparing-a-USB-Flashdrive-for--opt-docker).

By the end of this step you will have:
* Started Home Assistant as a Docker container.
* Visited the Home Assistant URL for configuration.

# Container vs. Appliance
If you are familiar with Home Assistant's Raspberry Pi appliance, the image that is written directly to a flash drive, Home Assistant running in a Docker container may feel like it's lacking in features. For example, there's no supervisor or add-ons store. This is not a shortcoming so much as it is by design. Take a look at the list below of what's missing and what can provide that function.

* Supervisor -- Portainer takes on the role of container management.
* Add-on Store -- Search [Docker Hub](https://hub.docker.com) for 'home assistant add-ons'. You will find many containers that can be run.
* Configuration File Editor -- files can be edited directly in the bind-mounted directory or remotely using using Visual Studio Code's 'Visual Studio Code Remote - SSH' extension.

# Running Home Assistant
The Ansible playbook [run-homeassistant-docker.yml](https://github.com/DavesCodeMusings/CloudPi/blob/main/run-homeassistant-docker.yml) takes care of creating the /opt/docker/homeassistant/config directory for persistent storage of Home Assistant's configuration files. Portainer can be used to stop and/or remove the Home Assistant container. Because the config directory holds all the important data, no reconfiguration is needed after stopping and restarting, even if the container is removed.

# Logging In and Set Up
Once Home Assistant is running, it can be accessed using the Raspberry Pi's IP address and port 8123. If you have set up DNS wildcards and Nginx virtual host redirection as part of the infrastructure enhancements, a URL similar to http://homeassistant.raspberrypi.home will work as well.

Home Assistant can be configured in a wide variety of ways depending on your needs. See the [Home Assistant documentation](https://www.home-assistant.io/docs/) for help with configuring.

# Next Steps
Many Internet of Things (IoT) devices communicate their status and take instructions via a message broker called [MQTT](https://en.wikipedia.org/wiki/MQTT). Having an MQTT broker available will give Home Assistant the ability to control these devices.

Another nice feature to have in Home Assistant is a flow tool like [NodeRED](https://en.wikipedia.org/wiki/Node-RED) that can take inputs, like MQTT messages, and make decisions on how to act upon them using a custom designed flow. This can often provide more control options than what comes built into Home Assistant.

Running both of these tools as Docker containers is covered in the next section, [Running Mosquitto and Node-RED](Running-Mosquitto-and-Node-RED)

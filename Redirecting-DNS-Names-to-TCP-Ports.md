# Summary
In this step, a Docker container of an Nginx web server will be started and configured to redirect any web requests in the format of application.raspberrypi.home to the appropriate port number. For example, http://portainer.raspberrypi.home will automatically bring up http://portainer.raspberrypi.home:9000, because the web interface to Portainer is accessed using port 9000. This saves users the task of remembering all the various port numbers.

Before starting on this step, make sure DNS is set up with a wildcard hostname as shown in the step for [Serving DNS Requests](Serving-DNS-Requests). You will also need a working Docker setup as configured in [Installing Docker and Portainer](Installing-Docker-and-Portainer)

By the end of this step you will have:
* Started Nginx as a container in the Docker environment.
* Learned how to configure redirection for additional virtual hosts.
* Learned how to test and load a new Nginx configuration without restarting the container.

# Why Nginx and why in a Docker container?

# Starting Nginx

# Adding to the List of Virtual Hosts

# Updating the Config Without Interruption

# Serving Static HTML

# Next Steps

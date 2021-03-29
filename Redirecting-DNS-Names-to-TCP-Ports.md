# Summary
In this step, a Docker container of an Nginx web server will be started and configured to redirect any web requests in the format of application.raspberrypi.home to the appropriate port number. For example, http://portainer.raspberrypi.home will automatically bring up http://portainer.raspberrypi.home:9000, because the web interface to Portainer is accessed using port 9000. This saves users the task of remembering all the various port numbers.

Before starting on this step, make sure DNS is set up with a wildcard hostname as shown in the step for [Serving DNS Requests](Serving-DNS-Requests). You will also need a working Docker setup as configured in [Installing Docker and Portainer](Installing-Docker-and-Portainer)

By the end of this step you will have:
* Started Nginx as a container in the Docker environment.
* Learned how to configure redirection for additional virtual hosts.
* Learned how to test and load a new Nginx configuration without restarting the container.

# Why Nginx and Why in a Docker Container?
Nginx is not the only piece of software that can redirect HTTP requests for virtual hosts, but it is one of the few that does it with just a few lines in a config file. Running Nginx in a Docker container means most of the work is done already and only a few tweaks are required for configuration. All of this is in the file /etc/nginx/default.conf.

# Starting Nginx
The Ansilbe playbook [run-nginx-docker.yml](https://github.com/DavesCodeMusings/CloudPi/blob/main/run-nginx-docker.yml) takes care of creating a default.conf, bind-mapping it to the Raspberry Pi filesystem and pre-populating it with some of the commonly used virtual hosts. These include redirects for the Portainer, Nextcloud, and Home Assistant applications.

Simply copy the files and type `ansible-playbook run-nginx-docker.yml` to use Nginx to forward the basic set of virtual hosts.

# Adding to the List of Virtual Hosts

Adding new virtual host entries is done by editing /opt/docker/nginx/default.conf. Using the redirections already included, it should be easy to copy one of the entries and change it to fit the new virtual host name and port number.

Below is an example for a new [Node Red](https://en.wikipedia.org/wiki/Node-RED) instance running on port 1880. Two other virtual server entries are included for context with Node Red in the middle.
```
server {
    server_name nextcloud.uno.home;
    return 301 http://nextcloud.uno.home:8080;
}
server {
    server_name node-red.uno.home;
    return 301 http://node-red.uno.home:1880;
}
server {
    server_name portainer.uno.home;
    return 301 http://portainer.uno.home:9000;
}
``` 
That's really all tehre is to it. If you can use a text editor, you can set up a virtual host redirection.

# Updating the Config Without Interruption
Nginx reads its configuration file once at start up and use that configuration until it's stopped and restarted again. Restarting is quick, but there is a better way that avoids outages entirely.

# Serving Static HTML

# Next Steps

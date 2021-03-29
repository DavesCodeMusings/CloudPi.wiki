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
    server_name nextcloud.raspberrypi.home;
    return 301 http://nextcloud.raspberrypi.home:8080;
}
server {
    server_name node-red.raspberrypi.home;
    return 301 http://node-red.raspberrypi.home:1880;
}
server {
    server_name portainer.raspberrypi.home;
    return 301 http://portainer.raspberrypi.home:9000;
}
``` 
That's really all there is to it. If you can use a text editor, you can set up a virtual host redirection.

# Updating the Config Without Interruption
Nginx reads its configuration file once at start up and use that configuration until it's stopped and restarted again. Restarting is quick, but there is a better way that avoids outages entirely. Two commands: `service nginx configtest` and `service nginx reload` will validate the configuration file and reloaded the new information in it without ever stopping Nginx. The trick is, the commands have to be run from a command prompt inside the Nginx container.

Using Portainer is one way to execute commands inside Nginx (or any other running container.) Simply do the following:
1. Log into Portainer.
1. Navigate to the list of running containers and find Nginx.
1. Look in the quick actions column for Nginx and click on the icon that looks like a 'greater-than' command prompt with an underscore. Like this: **>_**
1. When the Container Console screen comes up, click Connect.

Et voilà! You're in. There should be a rectangular black window and a command prompt like: root@nginx:/#

Type the `service nginx configtest` and `service nginx reload` commands here and the Nginx configuration will be updated.

# Serving Static HTML
While the main goal of using Nginx was to allow virtual host URLs to seamlessly transform into URLs with port numbers, Nginx can also be used to serve stat HTML web pages. By static HTML, it means no PHP scripting or anything dynamic on the server side, but it can still be useful. In the directory /opt/docker/nginx/content, you'll find an index.html file placed there by the Ansible playbook.

You can use this feature of Nginx to run a small, informational intranet or as a way to make some read-only files available to client computers. Any requests to the Raspberry Pi on port 80 that do not match one of the virtual host definitions will end up going to the static HTML web werver. For example, consider http://www.raspberrypi.home.
1. There's no specific DNS record, but www.raspberrypi.home matches the wildcard, so the IP address of raspberrypi.home is used.
1. Nginx gets the HTTP request on the standard port (80) for www.raspberrypi.home.
1. There is no matching virtual host for www.raspberrypi.home, so there's no redirection.
1. Nginx instead serves up index.html from its /usr/share/nginx/html directory which is bind-mounted to /opt/docker/nginx/content.
1. The user sees /opt/docker/nginx/content/index.html displayed in their browser.

That's it. There's nothing more to it for serving web requests except for maybe adding more content. It's interesting to note that with DNS wildcards, anything not matching one of the Nginx virtual hosts will result in /opt/docker/nginx/content/index.html being displayed.

# Next Steps
With the completion of virtual host redirection, your home-based cloud applications are now accessible using URLS like http://portainer.raspberrypi.home making the installation easier to use and more professional looking. You can stop here and look back on a job well done, or you can forge ahead under the mantra of "If it's not broken, it doesn't have enough features yet."

If you've decided you want to add DHCP to your list of hosted services, see the step for [Serving DHCP Requests](Serving-DHCP-Requests). Otherwise, you can leave that task with your internet router and move on to [Installing Home Assistant](Installing-Home-Assistant).
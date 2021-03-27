# Summary
Someone once said, "If it's not broken, it doesn't have enough features yet." The same can be said about the Raspberry Pi cloud at this stage. It's not broken, but it is lacking a couple key features. Connections to the Pi and its web-based services are made by using its IP address and a port number. That IP address is assigned by DHCP and can change.

Consider these scenarios:
1. The Raspberry Pi is shutdown for a while and when it comes back it has a different IP address. Now you have to reconfigure all your Nextcloud clients to point to the new IP.
1. You've got a shiny new laptop you want to connect and start pulling your files from Nextcloud to the local hard drive, but you can't remember what the Nextcloud port number is.
1. You're tired of typing an IP address into the browser every time you want to manage your Nextcloud or Portainer apps. There must be a better way.

These are legitimate complaints. After all, public cloud services have easy to remember names, like dropbox.com. There's no need to fret over IP addresses and port numbers. The same can be done with the Raspberry Pi cloud. All it takes is [DNS](https://en.wikipedia.org/wiki/Domain_Name_System) and an [Nginx](https://en.wikipedia.org/wiki/Nginx) web server.

I've included a [DHCP server](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol) [Ansible playbook](https://github.com/DavesCodeMusings/CloudPi/blob/main/install-dhcp.yml) as well, but it is not strictly necessary.

# You had me at static IP, but why Nginx and DNS? 
DNS and Nginx each solve a specific shortcoming. DNS translates named URLs like http://raspberrypi.home into IP addresses. Nginx can be configured to take URLs like http://nextcloud.raspberrypi.home and forward the request to the appropriate port number. The average home internet router simply forwards any DNS requests to the ISPs DNS servers. It won't know how to deal with locally assigned names, much less do any kind of port redirection. Advanced features require hosting these services on the Raspberry Pi.

# Static IP
There are [hundreds of tutorials](https://duckduckgo.com/?q=raspberry+pi+os+static+IP) that cover setting up a static IP on Raspberry Pi OS. I won't repeat the instructions here. I will refer you to the files /etc/dhcpcd.conf, where the static network informaion can be specified, and /etc/resolv.conf where your current DNS server information is stored.

Between the comments in the files, man pages, and online tutorials, I'm confident you can figure it out. Just remember to reboot for it to take effect. And, don't forget to make your SSH connection to the new IP address.

# Domain name lookups with DNS
Nginx redirection depends on a unique feature of DNS called a wildcard CNAME. I doubt this feature is present on many internet routers, so DNS is configured on the Raspberry Pi as a first step.

A wildcard CNAME is just like it sound.s A CNAME is a pointer. A wildcard is a character like * that represents any combination of characters. Just like ls *.txt will list all files ending in .txt, a wilcard CNAME like *.raspberrypi.home will match all domain names ending in .raspberrypi.home and send them to the same IP address.

Properly set up, a wildcard CNAME will result in requests for http://portainer.raspberrypi.home and http://nextcloud.raspberrypi.home both going to raspberrypi.home. The same is true for www.raspberrypi.home or any other name you can come up with. When Home Assistant is installed, http://homeassistant.raspberrypi.home will resolve to the Pi's IP address with no manual configuration needed.

Nginx takes care of getting the connections to the right ports, but that comes a little later.

ISC's BIND9 server was chosen for the DNS infrastructure. It's configuration is all text based, and there are a few files involved, so it's not incredibly friendly at the outset. There's also no official containerized version from ISC, so the apt repository is used instead.

Because of this complexity, the Ansible playbooks for [installing DNS](https://github.com/DavesCodeMusings/CloudPi/blob/main/install-dns.yml) and [configuring local zones](https://github.com/DavesCodeMusings/CloudPi/blob/main/configure-local-dns.yml) are set up to automate as much as possible. But, the system must be properly configured with a static IP address, network mask and gateway ahead of time. The DNS servers should be pointing to the ISP's primary and secondary DNS. And, if you plan to change your Pi's hostname, do it before installing DNS.

The wildcard CNAME should take care of most DNS queries to the Pi. For more advanced administration, see [the BIND9 manual](https://bind9.readthedocs.io/en/latest/) 

# Web site redirection with Nginx
The Nginx web server is installed using a Docker container. The [Ansible playbook](https://github.com/DavesCodeMusings/CloudPi/blob/main/run-nginx-docker.yml) takes care of all the detail, but Nginx is pretty simple form the start. All that is required to get URLs to redirect to a URL with a port number, is to create a server { } definition in /opt/docker/nginx/default.conf. There's already a commented example for a Portainer redirect included.

Nginx needs to be restarted or reloaded to pick up any changes. That involves either using Portainer to stop and start the container or, also in Portainer, connecting to the Nginx console via /bin/bash to run two commands. The first is `service nginx configtest` to verify the validity of default.conf. The second is `service nginx reload` to read the new configuration.

Details of how to do this within Portainer can be found in the [Portainer documentation](https://documentation.portainer.io/)

# Optional DHCP
Adding a DHCP server to the Pi is not strictly necessary unless your internet router's DHCP refuses to let you reconfigure the DNS servers it hands out. Or, you may want to undertake it as a learning experience.

ISC's DHCP server from an apt package is used, similar to the way BIND9 was installed. There is a newer DHCP product called Kea, which is recommended by ISC for new installs. But, for a small home network, the old DHCP server is so dead simple to administer it's hard to justify the added complexity presented by the myriad options in Kea.

As usual, [an Ansible playbook](https://github.com/DavesCodeMusings/CloudPi/blob/main/install-dhcp.yml) takes care of the details. And like DNS, the Pi should be using a static IP with a stable configuration of all network properties.

Before running the playbook, the range of DHCP addresses can be adjusted using the variables dhcp_range start and stop. This is important to avoid address conflicts when there's more than one DHCP server listening on the network. Either turn off your router's DHCP and let the Pi do it all or set the ranges so they're not overlapping. If you run both, just remember only the Pi assigned addresses will have the internal DNS servers configured.

# Next Steps

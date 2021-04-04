# Summary
In this step, there is nothing to be configured. It is simply a discussion of the benefits and alternatives to setting up your Pi with a [static IP](Static-IP-and-Custom-Hostname), [DNS server](Serving-DNS-Requests), [Redirecting Virtual Hosts](Redirecting-Virtual-Hosts), and [DHCP server](Serving-DHCP-Requests). If you already know what you want to do, feel free to move on to those steps. Otherwise, read on.

By the end of this step, you will understand the benefits and alternatives for:
* Managing a static IP on the Raspberry Pi.
* Providing custom domain name loopk-ups with a BIND9 server hosted on the Pi.
* Automatically redirecting web requests to the appropriate port numbers with Nginx.
* Providing client IP addresses and other network information with DHCP.
* Centralizing account credentials with LDAP

# The Problem
Someone once said, "If it's not broken, it doesn't have enough features yet." The same can be said about the Raspberry Pi cloud at this stage. It's not broken, but it is lacking a couple key features. Connections to the Pi and its web-based services are made by using its IP address and a port number. That IP address is assigned by DHCP and can change.

Consider these scenarios:
1. The Raspberry Pi is shutdown for a while and when it comes back it has a different IP address. Now you have to reconfigure all your Nextcloud clients to point to the new IP.
1. You've got a shiny new laptop you want to connect and start pulling your files from Nextcloud to the local hard drive, but you can't remember what the Nextcloud port number is.
1. You're tired of typing an IP address into the browser every time you want to manage your Nextcloud or Portainer apps. There must be a better way.
1. You just bought a second Raspberry Pi it seems silly to have them both named raspberrypi.
1. You've added a shiny new application in a Docker container and now you have to duplicate everyone's username and password so they can use it.

These are legitimate complaints. After all, public cloud services have easy to remember names, like dropbox.com. There's no need to fret over IP addresses and port numbers. And having the same hostname for every Pi is confusing.

Below are solutions to consider.

# Static IP and Custom Hostname
Keeping the same IP address for your raspberry Pi will make it easier to find. This is particularly handy for protocols like DNS and DHCP where clients use IP addresses rather than hostnames to initiate contact. If you plan to use the Pi to server DNS, DHCP, or both, it's advisable to have an IP address that doesn't change.

If you've decided to let your home internet router continue managing DHCP requests, but you still want a stable IP address for the Pi, consider making a DHCP reservation for your Pi in the internet router's configuration. This is one way to ensure it won't change on a whim. And, it has the advantage of keeping a record of which IP is assigned. This can ease the task of IP management if you plan to use a number of statically assigned addresses on your network.

You may also decide you want to assign a static address to the Pi. This is a must if you want shut off your router's DHCP service and use the Pi for that function instead. Or you may want to run two DHCP servers, one on the router and one on the Pi to offer redundancy.

If you decide to use a Static IP address, the procedure is laid out in the step for [Static-IP and Custom Hostname](Static-IP-and-Custom-Hostname). It also has the instructions for changing the hostname.

# Serving DNS Requests
Some home internet routers offer a feature called [Multicast DNS (mDNS)](https://en.wikipedia.org/wiki/Multicast_DNS) that can automatically assign DNS names to compatible clients. If your Pi magically appeared in your router's list of devices as 'raspberrypi.local', chances are good you have this feature on your network. You can certainly continue to use this. There's no setup involved, it simply works. But if you want to use more advanced features of DNS, you'll need to host it on the Pi.

The availability of DNS wildcards is the main reason to host DNS on the Pi rather than letting the internet router continue to manage it. A wildcard DNS name allows a single character like * to represent any combination of characters. Just like ls *.txt will list all files ending in .txt, a wilcard DNS entry like *.raspberrypi.home will match all domain names ending in .raspberrypi.home and send them to the same IP address.

The advantage is, names like nextcloud.raspberrypi.home and homeassistant.raspberrypi.home can be configured to resolve to the IP address of the Pi. There's no configuration required beyond the initial wildcard DNS entry. So when you bring up a new application in the Docker environment, you can simply type 'http://newapp.raspberrypi.home:portnumber' into the browser and the DNS server will ensure it goes to the IP address of the Pi.

Choose a domain name like .home, .lan, or one of the other reserved names for home networks (just not .local) and you can serve requests to the Pi with the .home domain while still allowing your router's mDNS to assign .local names to your clients. You could also make a DNS entry for every client on your network, but this can quickly become cumbersome for more than a few devices.

If you want host DNS on the Pi, see the step for [Serving DNS Requests](Serving-DNS-Requests). And, you may have noticed with the http://newapp.raspberrypi.home:portname:portnumber example, the port number is still required. The next section for discusses using Nginx to eliminate that requirement and have http://newapp.raspberrypi.home get you to the right place.

To set this up, see the step for [Serving DNS Requests](Serving-DNS-Requests).

# Redirecting Virtual Hosts
[Nginx](https://en.wikipedia.org/wiki/Nginx) is a minimalist web server with a variety of uses. It can server simple HTML files, but many times it is used as a reverse proxy or load balancer. The little Raspberry Pi cloud doesn't require those features just yet, but it will benefit by using Nginx for HTTP redirection.

[HTTP redirection](https://en.wikipedia.org/wiki/URL_redirection) is a feature of web servers that allows them to give a new location for content that has moved. When the browser gets the message, it simply takes the user to the new location. Using Nginx, a redirect can be configured to send requests for http://portainer.raspberrypi.home to http://portainer.raspberrypi.home:9000, which is the port number required to access Portainer. Once the browser has pulled up the new location, Nginx is no longer part of the process. And, all of this is completely transparent to the end user.

Of course, the wildcard address that resolves the DNS name of portainer.raspberrypi.home to the IP address of the Raspberry Pi is a requirement for this to work. But, once DNS is setup with the wildcard and clients are using the Pi to resolve names, setting up a new app in Nginx requires only a few lines of configuration to handle the redirection.

The alternative to this is to simply continue using port numbers. You could set up some favorites in your browser and never have to remember if port 9000 is Portainer or Nextcloud. I've been accessing my internet router's web-based management this way for years. It certainly works.

If you want this feature for your Pi, first make sure you have the pi set up for [serving DNS requests](Serving-DNS-Requests), then have a look at the step for [Redirecting Virtual Hosts](Redirecting-Virtual-Hosts)

# DHCP
[DHCP](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol) is the protocol nobody cares about unless it's not working. You'd have a hard time finding a home internet router that doesn't provide DHCP services. You plug in a new device or attach to wireless and you get an IP address, it's as simple as that. If you can convince your internet router to hand out your Raspberry Pi IP address as the primary DNS server for the network, you could skip DHCP altogether.

Reasons to consider using DHCP on the Pi would be for either more control over the [DHCP options](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol#Options) being handed to clients or to add some redundancy and fault-tolerance by having two DHCP servers on the network. Granted, if your router dies, you won't be surfing the net, but at least you'll have an IP address and access to your Raspberry Pi cloud.

> Perhaps the best reason for hosting DHCP on the Pi is that it allows for dynamic DNS. Dynamic DNS simply means whenever a host asks the DHCP server for an IP address, that request is relayed to the DNS server so it can automatically create a DNS entry. This has the advantage of allowing every host on the network to be addressable by DNS name, but it does require additional set up and because of that it's beyond the scope of this tutorial. 

If you want to install DHCP, there is an Ansible playbook. See the step for [Serving DHCP Requests](Serving-DHCP-Requests) for that. And since BIND9 is such a widely used DNS server, there are plenty of [tutorials on the web](https://duckduckgo.com/?q=BIND9+dynamic+DNS) if you want to try Dynamic DNS.

# Authenticating with LDAP
The Lightweight Directory Access Protocol (LDAP) provides a way for computers to centralize the list of user accounts and passwords. Any operating system or application that is "LDAP enabled" can take advantage of this and not have to store user credentials locally. For the system administrator, this can be a big time saver. Creating a single username and password is preferable to having to maintain three or more sets of accounts in various applications.

The alternative, of course, is to continue using individual, local accounts for each application. Also, not every application supports LDAP.

# Next Steps
By now hopefully you've had some time to decide what setup is best for you home network. At a bare minimum, I would suggest changing the hostname of the Pi and either putting a DHCP reservation in your router's configuration or setting a static IP. The rest of the steps will certainly add a level of professionalism to your setup, but none is strictly necessary.

Remember, "If it's not broken, it doesn't have enough features yet." Fewer features means fewer potential problems. The trade off is typing a lot of IP addresses and port numbers.

Depending on what steps you're interested in, see any or all of the following:
* [Setting a Static IP and Custom Hostname](Setting-a-Static-IP-and-Custom-Hostname)
* [Serving DNS Requests](Serving-DNS-Requests)
* [Redirecting DNS Names to TCP Ports](Redirecting-DNS-Names-to-TCP-Ports)
* [Serving DHCP Requests](Serving-DHCP-Requests)
* [Authenticating Users With LDAP](Authenticating-Users-With-LDAP)

If you don't care about any of this, feel free to skip ahead to [Running Home Assistant](Running-Home-Assistant).
Someone once said, "If it's not broken, it doesn't have enough features yet." The same can be said about the Raspberry Pi cloud at this stage. It's not broken, but it is lacking a couple key features.

Consider these scenarios:
1. The Raspberry Pi is shutdown for a while and when it comes back it has a different IP address. Now you have to reconfigure all your Nextcloud clients.
1. You've got a shiny new laptop you want to connect and start syncing files, but you can't remember what the Nextcloud port number is.
1. You're tired of typing an IP address into the browser every time you want to manage your Nextcloud or Portainer apps.

These are legitimate complaints. After all, public cloud services all have easy to remember names, like dropbox.com. There's no need to fret over IP addresses and port numbers. The same can be done with the Raspberry Pi cloud. All it takes is DNS and an Nginx web server. I've included a DHCP server Ansible playbook as well, but it is not strictly necessary.

# You had me at static IP, but why Nginx and DNS? 
DNS and Nginx each solve a specific shortcoming. DNS translates named URLs like http://raspberrypi.home into IP addresses. Nginx can be configured to take URLs like http://nextcloud.raspberrypi.home and forward the request to the appropriate port number. The average home internet router simply forwards any DNS requests to the ISPs DNS servers. It won't know how to deal with locally assigned names, much less do any kind of port redirection. Advanced features require hosting these services on the Raspberry Pi.

# Static IP
There are [hundreds of tutorials](https://duckduckgo.com/?q=raspberry+pi+os+static+IP) that cover setting up a static IP on Raspberry Pi OS. I won't repeat the instructions here. I will refer you to the files /etc/dhcp/dhcpcd.conf and /etc/resolv.conf where the information is stored. Between the comments in the files, man pages, and online tutorials, I'm confident you can figure it out.

# Web site redirection with Nginx
The Nginx web server is installed using a Docker container. The

# Domain name lookups with DNS

# Optional DHCP

# Next Steps

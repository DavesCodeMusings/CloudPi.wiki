Someone once said, "If it's not broken, it doesn't have enough features yet." The same can be said about the Raspberry Pi cloud at this stage. It's not broken, but it is lacking a couple key features.

Consider these scenarios:
1. You've got a shiny new laptop you want to connect, but you can't remember what the Nextcloud port number is.
1. The Raspberry Pi is shutdown for a while and when it comes back it has a different IP address.
1. You're tired of typing an IP address in to the browser every time you want to access your cloud.

These are legitimate complaints. After all, public cloud services all have easy to remember names, like dropbox.com. There's no need to fret over IP addresses and port numbers. The same can be done with the Raspberry Pi cloud. All it takes is DNS and an Nginx web server. I've included a DHCP server Ansible playbook as well, but it is not strictly necessary.

# Why DNS and Nginx? 
Each one of these applications solves a specific shortcoming. DNS translates names like raspberrypi.home into IP addresses. Nginx can be configured to take names like nextcloud.raspberrypi.home and forward the request to the appropriate port number. The average home internet router simply forwards any DNS requests to the ISPs DNS servers. It won't know how to deal with locally assigned names, much less do any kind of port redirection.

# Domain Name Service (DNS)

# Web site redirection (Nginx)

# Optional DHCP

# Next Steps

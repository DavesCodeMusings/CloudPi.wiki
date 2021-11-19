When first booted up, Raspberry Pi OS has a hostname of raspberrypi, no domain name, and gets its IP address from DHCP. In this step, the Pi will be configured with a static IP address, a new hostname and a domain name. The static IP and domain name are required because the Pi will be configured to serve DNS and DHCP requests in the next steps.

At the end of this step you will have:
* Learned how to find your current DNS configuration in /etc/resolv.conf.
* Edited /etc/dhcpcd.conf to set static network parameters.
* Change the system's host and domain name in /etc/hostname.
* Updated the system's hostname and IP address in /etc/hosts. 

# Setting a Static IP
There is no option in raspi-config or any other delivered utility that makes it easy to setup a static IP address. The process requires digging into some system files. Fortunately, there are only two of them: /etc/resolv.conf and /etc/dhcpcd.conf

Here are the steps:
1. Use the command `cat /etc/resolv.conf` to display your current DNS servers. Remember these IPs or write them down.
1. Open up /etc/dhcpcd.conf with your favorite text editor. (Don't forget sudo.)
1. Look for a comment line that begins with '# Example static IP configuration:'
1. Make the appropriate changes to the values of static ip_address, static routers, and static domain_name_servers. (Remember those from resolv.conf?)
1. Save the file and exit.

Below is an example showing the edited parts of /etc/dhcpcd.conf:
```
# Example static IP configuration:
interface eth0
static ip_address=192.168.0.19/24
#static ip6_address=fd51:42f8:caae:d92e::ff/64
static routers=192.168.0.1
static domain_name_servers=192.168.0.1 208.67.222.222
```
> I am not using IPv6, so that line is still commented. My DNS servers are my internet router as primary and a public DNS server as secondary.
# Changing the Hostname
You can call your Raspberry Pi by the default name of raspberrypi if you want. The problem is, it has no assigned domain name. To be a DNS server for the local network, the Pi has to have a domain name to serve.

## Choosing a Hostname
If you like the default hostname and don't care about the domain name, just use raspberrypi.home. If you have a registered domain name, you can use that. If not, stick with .home or one of the other private DNS namespaces called out in Appendix G of [RFC6762](https://tools.ietf.org/html/rfc6762). Name your server after a character from the movie Toy Story, like the Debian distribution names if you want to. Something like buster.home or bullseye.lan are perfectly good examples.

## Editing the Files
Once you have a host and domain name in mind, it needs be recorded in two files: /etc/hostname and /etc/hosts.

Here are the steps:
1. Open /etc/hostname with your favorite text editor (don't forget sudo) and replace 'raspberrypi' with the name you've chosen (e.g. bullseye.home)
1. Save and exit.
1. Use the command `ifconfig eth0` to display the IP address of the Pi.
1. Open /etc/hosts with a text editor.
1. The last entry with raspberrypi on the right-hand side can be deleted.
1. Create a new line with the IP address of the Pi, followed by a tab or spaces, and the hostname you've chosen.

## Verifying
Use `cat /etc/hostname` and `cat /etc/hosts` to double-check the configuration. It should look similar to what's shown below.
```
pi@uno:~ $ cat /etc/hostname
uno.home
pi@uno:~ $ cat /etc/hosts
127.0.0.1       localhost
192.168.0.19    uno.home
```
> Note: IPv6 addresses have be removed from the /etc/hosts output to aid clarity.

## Restarting
Some changes take effect only after a system restart. Use the command `sudo shutdown -r now` to reboot.

# Next Steps
Congratulations, you now have a Raspberry Pi with its own custom domain and an IP address that will never change. You can now move on to [Serving DNS Requests](Serving-DNS-Requests).
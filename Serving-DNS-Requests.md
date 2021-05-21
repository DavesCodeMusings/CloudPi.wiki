# Summary
In this step, DNS is done in two parts. First, there is an [Ansible playbook to install BIND9 and configure DNS forwarding](https://github.com/DavesCodeMusings/CloudPi/blob/main/install-dns.yml). The next part involves an [Ansible playbook to configure the zonefiles for the domain](https://github.com/DavesCodeMusings/CloudPi/blob/main/configure-local-dns.yml). Used together, these playbooks will result in a DNS entry for the Raspberry Pi along with a wildcard to resolve any virtual sub-domains to the Raspberry Pi's address.

If you haven't assigned your Pi a domain name and a static IP yet, see the step for [Static IP and Custom Hostname](Static-IP-and-Custom-Hostname) before proceeding.

By the end of this step you will have:
* Installed ISC's BIND9 DNS server for basic forwarding of requests to your ISP.
* Configured zone files to answer DNS requests for your network's domain.
* Learned a few of the commands that can be used to verify proper DNS setup.

# About BIND 9 Installation
ISC's BIND9 server was chosen for the DNS infrastructure. BIND is one of the most widely used DNS servers, so there's plenty of documentation and tutorials surrounding it's administration if needed. The configuration is all text based, and there are a few files involved, but the Ansible playbooks do a lot of the hard work.

There are some containerized versions of BIND9, but nothing on [Docker Hub](https://hub.docker.com) is listed as 'official' from ISC. Given this and the fact that DNS is more of a basic network service than most containerized apps, BIND9 from the apt repository is used instead.

# Installation and Forwarding DNS
The [first Ansible playbook](https://github.com/DavesCodeMusings/CloudPi/blob/main/install-dns.yml) takes care of installing BIND9 from the apt repository. It will also configure the current DNS servers as forwarding destinations. What this means is any queries to the local DNS server will be sent to the ISP's DNS servers (assuming those are your currently configured DNS servers.) Doing this instead of going straight to a root server results in less traffic on the already heavily loaded root servers.

What this first playbook does not do is to configure any of the local devices in DNS so that names like raspberrypi.home can be resolved. That's taken care of in the next section. For now, just run `ansible-playbook install-dns.yml`.

# Configuring Local Zone Files
A zone file is what DNS uses to get information about a domain. The [second Ansible playbook](https://github.com/DavesCodeMusings/CloudPi/blob/main/configure-local-dns.yml) will set up a zone file for forward look-ups (name to IP address) and and a zone file for reverse look-ups (IP address to name.) It will put in a record for the Raspberry Pi host and a wildcard for subdomains of the Raspberry Pi host's name. Together with Nginx, this will take care of sending URLs like http://nextcloud.raspberrypi.home to the Raspberry Pi on the correct port number.

All of the information the Ansible playbook needs to do its job is taken from the existing network setup of the Raspberry Pi. Before setting up the local zone files, make sure the Pi is configured with a hostname and a domain name and that those names will not change. The Pi should also have a static IP Address or a DNS reservation to ensure the IP address will not change.
 
If everything is ready to go, run the Ansible playbook witht he command `ansible-playbook configure-local-dns.yml`.

Entries for your router, the Raspberry Pi host, and wildcard DNS name pointing to the Raspberry Pi host are provided automatically. Additional host records can be added to DNS manually. See the [BIND9 manual](https://bind9.readthedocs.io/en/latest/) and existing zone files or look to the Ansible playbook for cues on how to do it.

# Testing
Basic testing of the DNS server is included in the Ansible playbooks. If you want to add more DNS records for devices on your network, some of the useful utilities are:

* named-checkzone
* named-checkconf
* nslookup 127.0.0.1 or dig @127.0.0.1

The first two will check for mistakes that can cause your DNS server to refuse to start. The final two are a handy way to do lookups using the local server for DNS.

# Config Changes
To make the Pi use its own DNS server, the familiar /etc/dhcpcd.conf file needs to be edited again to update the line defining with 'static domain_name_servers'. A restart will make the changes take effect.

# Next Steps
If your reason for setting up DNS was to use wildcard addresses with Nginx redirection, see the [Redirecting DNS Names to TCP Ports](Redirecting-DNS-Names-to-TCP-Ports) step next.
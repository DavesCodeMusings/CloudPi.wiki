# Summary
Installing DNS is done in two steps. First, there is an [Ansible playbook to install BIND9 and configure DNS forwarding](https://github.com/DavesCodeMusings/CloudPi/blob/main/install-dns.yml).

ISC's BIND9 server was chosen for the DNS infrastructure. It's configuration is all text based, and there are a few files involved, so it's not incredibly friendly at the outset. There's also no official containerized version from ISC, so the apt repository is used instead.

Because of this complexity, the Ansible playbooks for [installing DNS](https://github.com/DavesCodeMusings/CloudPi/blob/main/install-dns.yml) and [configuring local zones](https://github.com/DavesCodeMusings/CloudPi/blob/main/configure-local-dns.yml) are set up to automate as much as possible. But, the system must be properly configured with a static IP address, network mask and gateway ahead of time. The DNS servers should be pointing to the ISP's primary and secondary DNS. And, if you plan to change your Pi's hostname, do it before installing DNS.

The wildcard CNAME should take care of most DNS queries to the Pi and it is configured by the Ansible playbook using the host and domain name of the Pi. For example, if your Pi is named raspberrypi.home, the Ansible playboo will configure *.raspberrypi.home to resolve as raspberrypi.home. For more advanced administration, see [the BIND9 manual](https://bind9.readthedocs.io/en/latest/) 


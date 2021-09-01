# Summary

By now you should have a few web-based applications running: Portainer, Nextcloud, and possibly Home Assistant and Node Red. But, not a single one of them is configured for secure communication over HTTPS. One could argue that for a home network, encryption is not needed. But, with Nginx configured as a reverse proxy, it's really not that difficult to set up.

If you skipped over the section on [Serving DNS Requests](Serving-DNS-Requests) on the Pi yet, you'll need to complete it first for this to work.

As an alternative to configuring a reverse proxy, you could configure each web based application to use an SSL certificate. Check each application's documentation for instructions on how to do it.

# Why a Reverse Proxy?

The biggest advantage is ease of configuration. Rather than digging up the documentation on how to configure each individual application (and they're all different) you can simply configure Nginx with an SSL certificate and then use its reverse proxy features to take care of encrypted communication with the web browser.

> If you're wondering about the connection between Nginx and the web-based application (the backend), it's still unencrypted. But, with the applications are running on the same host as Nginx, that unencrypted traffic never leaves the host.

# Overview of Set-Up



# Generating a Self-Signed Certificate

In the [Cloud Pi repository](https://github.com/DavesCodeMusings/CloudPi) you will find two files for creating a self-signed certificate. The first, `template.cnf`, is a configuration file for openssl. It will need to be renamed and edited. The second, `generate-cert.sh`, is a shell script that will run openssl with all the command-line arguments needed to create a self-signed certificate.

Here are the steps:

1. Rename the file with the same name as your host. For example, if the host is raspi.home, copy `template.cnf` to `raspi.home.cnf`.
2. Edit the cnf file, looking for lines where there's nothing on the right side of the equal sign and filling in the appropriate values. Pay close attention to the DNS lines under [alt_names]. Use the sample shown below as a guide for what's expected.
3. Make `generate-cert.sh` executable and run it, like this: `chmod +x generate-cert.sh ; generate-cert.sh`

There should be a new file for the SSL certificate (like `/etc/ssl/certs/raspi.home.crt`) and one for its private key (/etc/ssl/private/raspi.home.key).

# Configuring Nginx for SSL

# Configuring Nginx as a Reverse Proxy


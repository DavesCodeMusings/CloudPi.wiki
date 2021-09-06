# Summary

By now you should have a few web-based applications running: Portainer, Nextcloud, and possibly Home Assistant and Node Red. But, not a single one of them is configured for secure communication over HTTPS. One could argue that for a home network, encryption is not needed. But, with Nginx already running, it's really not that difficult to install a certificate on Nginx and use it to provide SSL encryption for everything else with a technique called [reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy).

If you skipped over the section on [Serving DNS Requests](Serving-DNS-Requests) on the Pi earlier, you'll need to complete it first for this to work.

As an alternative to configuring a reverse proxy, you could configure each web based application to use an SSL certificate. If you go that route, check each application's documentation for instructions on how to do it.

# Why a Reverse Proxy?

The biggest advantage of SSL on Nginx with reverse proxy is ease of configuration. Rather than digging up the documentation on how to configure each individual application (and they're all different) you can simply configure Nginx with an SSL certificate and then use it as a front-end for encrypted communication with the web browser.

> If you're wondering about the connection between Nginx and the web-based application (the backend), it's still unencrypted. But, with the applications are running on the same host as Nginx, that unencrypted traffic never leaves the host.

# How Does It Work?
This type of setup works, because all web traffic goes to Nginx first and Nginx takes care of sending it to the correct destination. Here's a high-level overview:

1. A user enters an address into their web browser. (For example https://portainer.raspi.home)
2. The user's client is configured to use the raspi.home host for its DNS lookups, and DNS returns the address of the raspi.home itself (since everything is running on the one host.
3. The browser will contact the raspi.home host on port 443, because it is an https address.
4. Nginx is configured with a server directive that matches portainer.raspi.home and listens on port 443, so it will get the request.
5. Nginx is also configured with a proxy_pass directive that sends the request on to port 9000, where Portainer is listening. When Portainer answers, Nginx will send the rply back to the client's web browser.

As far as the user is concerned, they went to https://portainer.raspi.home. Nginx takes care of everything on the back end. This has two advantages. 1) The user does not need to remember port 9000 to get to Portainer. 2) Traffic is encrypted without having to set up Portainer with an SSL certificate.

# Overview of Set-Up

1. Create a self-signed certificate for the Raspberry Pi host and include [subject alternative names]() for all of the applications you want to use.
2. Configure Nginx to use the certificate.
3. Configure Nginx as a reverse proxy for each of the backend applications.

# Generating a Self-Signed Certificate

In the [Cloud Pi repository](https://github.com/DavesCodeMusings/CloudPi) you will find two files to help you when creating a self-signed certificate. The first file, `template.cnf`, is a configuration file for openssl. It will need to be renamed and edited. (There's an example below.)

The second file, `generate-cert.sh`, is a shell script that will run openssl with all the command-line arguments needed to create a self-signed certificate.

> There are also a number of tutorials on the web about how to create self-signed certificates with openssl. The trick is to find one that addresses the use of Subject Alternative Name (SAN) options in the certificate. 

Here are the steps:

1. Rename the file with the same name as your host. For example, if the host is raspi.home, copy `template.cnf` to `raspi.home.cnf`.
2. Edit the .cnf file, looking for lines where there's nothing on the right side of the equal sign and filling in the appropriate values. (Under [dn] and [alt_names] sections.) Use the sample shown below as a guide for what's expected.
3. Make `generate-cert.sh` executable with the command `chmod +x generate-cert.sh` and run it with `generate-cert.sh`

There should be a new file for the SSL certificate (like `/etc/ssl/certs/raspi.home.crt`) and one for its private key (/etc/ssl/private/raspi.home.key).

## OpenSSL .cnf file Example

If you have a host with a DNS name of raspi.home, your `raspi.home.cnf` file might look something like the example below. The information within the [dn] and [alt names] sections will still need to be customized for your set-up, so you can't just copy verbatim and expect it to work.

```
[req]
default_bits = 2048
prompt = no
default_md = sha256
x509_extensions = v3_req
distinguished_name = dn

[dn]
C = US
ST = Wisconsin
L = Madison
O = Home
emailAddress = root@raspi.home
CN = raspi.home

[v3_req]
subjectAltName = @alt_names

[alt_names]
DNS.1 = raspi.home
DNS.2 = esphome.raspi.home
DNS.3 = homeassistant.raspi.home
DNS.4 = nextcloud.raspi.home
DNS.5 = nodered.raspi.home
DNS.6 = node-red.raspi.home
DNS.7 = portainer.raspi.home
DNS.8 = test.raspi.home
DNS.9 = www.raspi.home
```

# Configuring Nginx to Use the Certificate

Here's a typical configuration for serving static files over https.
```
server {
    server_name www.raspi.home;
    listen       80;
    listen      443 ssl;
    ssl_certificate     /etc/ssl/certs/uno.home.crt;
    ssl_certificate_key /etc/ssl/private/uno.home.key;
    location / {
        root /usr/share/nginx/html;
        index index.html index.htm;
    }
}
```

Notice the `listen 443 ssl;` line and the `ssl_certificate` and `ssl_certificate_key` lines inside the `server` definition. These are what tell Nginx to use https and where the certificate is. Everything else in the `server` block is telling Nginx that it should serve files from /usr/share/nginx when it gets requests for www.raspi.home. This would be needed even without SSL.

With these changes in place, you should be able to restart Nginx and access any web pages you have configured over http and now https. Your browser may complain about the certificate being invalid, but that will be fixed up in the next section.

It's important to get static files over https working before moving on configuring the revers proxy.

# Configuring Clients to Trust the Certificate

One reason for using certificates is to provide encryption. The other reason is for proving the site's identity. Proof of identity is not very important when using your own web server on your own Raspberry Pi, but web browsers still expect the certificate to provide this proof. The problem come when there is a self-signed certificate. The browser doesn't know that it can trust the certificate unless you specifically tell it to.

With Firefox, this is easy. When you go to a site with a self-signed certificate, you get a warning and the option to add an exception. If you add the exception, Firefox will trust the site and won't warn you next time you visit.

With Microsoft Edge, it's a little more challenging. Edge is configured to use the Windows root certificate store. Fortunately, you are not the first person to use a self-signed certificate and plenty of information already exists on the internet. [All you have to do is search](https://duckduckgo.com/?q=microsoft+edge+self+signed+certificate).

>Firefox can also be configured to use the Windows certificate store. Instructions are in their [support article](https://support.mozilla.org/en-US/kb/setting-certificate-authorities-firefox). For Windows, the key is to use `about:config` and set the preference `security.enterprise_roots.enabled` to true.

For other browsers and operating systems, you'll need to use your internet searching skills.

# Configuring Nginx as a Reverse Proxy

Appended to the Nginx configuration file is another `server` definition for portainer.uno.home. It looks like this:

```
server {
    server_name portainer.raspi.home;
    listen      443 ssl;
    location / {
        proxy_pass http://portainer.raspi.home:9000/;
        proxy_set_header X-Forwarded-For $remote_addr;
    }
```

This `server` block applies to any requests for portainer.raspi.home on port 443. Notice how it is configured to listen only on port 443 and not port 80. These means you can still get to http://portainer.raspi.home:9000 without using the Nginx reverse proxy. This configuration does not prevent http connections or automatically redirect them to https, it simply enables SSL for anyone using the https address.

The reverse proxy configuration is defined in the `location /` block. The important directive here is `proxy_pass http://portainer.raspi.home:9000/;` This ensures any web browser looking for a https://portainer.raspi.home/ will have the request sent to to http://portainer.raspi.home:9000/ by Nginx. The `proxy_set_header X-Forwarded-For $remote_addr;` is just a way to let Portainer know the request actually came from the client's browser and not the host where Nginx is running. 

With this `server` definition in place, you should be able to get to Portainer using an https address. It's pretty simple, but there is a small problem when it comes to websockets.

# Configuring Nginx and Websockets
If you use Portainer's console feature, you may notice that it quite often closes unexpectedly. This is due to websocket timeouts.

Portainer uses websockets when creating the console connection to a container. Specifically, the console connections use Portainer's `/api/websocket/` URL. These websockets get proxied by Nginx too. But, Nginx puts a time limit on how long it will maintain the connection, and that limit is one minute. As long as data is flowing (i.e. you're typing commands) the connection stays open. However, if you pause for more than a minute, Nginx will close it.

The workaround for this is to extend the timeout for any websockets using `/api/websocket/` Here's the `server` definition that will do that:

```
server {
    server_name portainer.uno.home;
    listen      443 ssl;
    location / {
        proxy_pass http://portainer.uno.home:9000/;
        proxy_set_header X-Forwarded-For $remote_addr;
    }
    location /api/websocket/ {
        proxy_set_header Connection "upgrade";
        proxy_set_header Upgrade $http_upgrade;
        proxy_pass http://portainer.uno.home:9000/api/websocket/;
        proxy_read_timeout 600s;
        proxy_set_header X-Forwarded-For $remote_addr;
    }
}
```

Notice the new `location /api/websocket/` section and particularly the `proxy_read_timeout 600s;` directive. With this in place, you can now go 10 minutes without typing anything at the console prompt before it times out and Nginx drops the connection.

# Next Steps
Provided everything is working well with the Portainer, you can look into Nginx reverse proxy for the remaining web-based applications. Reverse proxy, and specifically reverse proxy with Nginx, is popular enough that most applications will feature it in their documentation.

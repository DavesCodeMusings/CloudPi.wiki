# Summary
In this optional step, you will install OpenLDAP and learn how to configure centralized accounts and passwords for the people using your home network. If you haven't assigned your Pi a domain name and a static IP yet, you'll want to complete the step for [Static IP and Custom Hostname](Static-IP-and-Custom-Hostname) before proceeding.

Alternatives to OpenLDAP exist with one of the more attractive being Samba in an Active Directory Domain Controller role. In this case Sambe would provide LDAP as part of its own directory services.

At the end of this step you will have:
* Installed the OpenLDAP server (slapd) and LDAP utilities.
* Set an LDAP admin password as part of installation.
* Verified your LDAP DC (domain component) is in sync with your DNS domain.
* Mass imported a list of users for your network.
* Explored administration tool options for continued maintenance.

>## Manual Installation
>Sorry, no Ansible playbook is going to get you up and running with one command this time. The reason is twofold: there is a configuration step for setting the admin password at the end of the apt install, and the user list is going to be unique to every install. So in this step, you'll have some command typing ahead of you.

# Why LDAP?
Portainer and Nextcloud both require a username and password to use them, but each application keeps its own record of those credentials.  Portainer and Nextcloud can also be configured to use LDAP authentication. This means you can setup a user and password once in LDAP and Portainer and Nextcloud will trust those credentials for verfying logins.

Portainer and Nextcloud are not the only applications that can do this. However, if you plan to install Home Assistant, be aware that Home Assistant's LDAP support is not as mature as many other apps at this time.

# Installation
Before installing, check the domain name for your host with the command `hostname -d`. It should return the DNS domain of your Pi, similar to the output below.
```
pi@raspberrypi:~ $ hostname -d
home
```

During the installation process, the DNS domain name is used to set the domain component (DC) of the the LDAP database.  If you do not see a domain name or it is not what you expected, revisit the step for [Static IP and Custom Hostname](Static-IP-and-Custom-Hostname) before you install LDAP.

If everything checks out, run these commands to get LDAP installed:
1. sudo apt-get update
1. sudo apt-get install -y slapd ldap-utils

During installation, you will be asked to provide and confirm an administrator password. Choose something appropriate for your security posture.

When installation is complete, run the command `ldapsearch -x -s base -b "" namingContexts` to see information about your initial shell of a database. If all goes well, you will see your DNS domain name represented in the namingContexts output. If you used a simple private DNS name like .home, you will see dc=home. A DNS name like .example.com will be shown as dc=example,dc=com.

# Importing the Initial User List
If everything checked out with installation, you can move on to adding people to the LDAP database with a one-time mass import. To do this, you'll create an LDIFF file and use the command `ldapadd -x -D "cn=admin,dc=home" -w password -f addPeople.ldif` to apply the changes to the LDAP database. You'll need to adjust some things before running the command, like dc=home should be the LDAP representation of your DNS domain, and password should be whatever you set the admin password to during installation. You'll also need the file below.

This is an example of a file called addPeople.ldif that can be used with the command above. It will create user accounts compatible with the Posix User Class. Obviously, you'll want to change the names.

```
# Create organizational units for people and groups.
dn: ou=People,dc=home
changetype: add
objectClass: organizationalUnit
ou: People

dn: ou=Groups,dc=home
changetype: add
objectClass: organizationalUnit
ou: Groups

# Create basic groups.
dn: cn=Everyone,ou=Groups,dc=home
changetype: add
objectClass: posixGroup
objectClass: top
gidNumber:10001
cn: Everyone
description: Everyone

dn: cn=Portainer Admins,ou=Groups,dc=home
changetype: add
objectClass: posixGroup
objectClass: top
gidNumber:10002
cn: Portainer Admins
description: Able to manage Docker containers

# Add users.
dn: uid=rocky,ou=People,dc=home
changetype: add
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: top
cn: Rocket J. Squirrel
cn: Rocky Squirrel
displayName: Rocket J. Squirrel
givenName: Rocket
initials: J
sn: Squirrel
uid: rocky
uidNumber: 11001
gidNumber: 10001
homeDirectory: /home/rocky

dn: uid=bullwinkle,ou=People,dc=home
changetype: add
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: top
cn: Bullwinkle J. Moose
displayName: Bullwinkle J. Moose
givenName: Bullwinkle
initials: J
sn: Moose
uid: bullwinkle
uidNumber: 11002
gidNumber: 10001
homeDirectory: /home/bullwinkle
```
Notice in the file how Rocket J. Squirrel has two cn: entries with an extra one for a nickname. This is perfectly acceptable for cn, but for other attributes, like uid or uidNumber, there should be only one. These are about the bare minimum attributes that can be specified and have the import run without error. There are additional attributes that can be used. Do quick [internet search for inetOrgPerson and posixAccount](https://duckduckgo.com/?q=LDAP+posixAccount+inetOrgPerson). These are the two classes used to represent the system users in this case.

Check the newly updated contents of you LDAP directory with the command `sudo slapcat -b "dc=home"`, replacing dc=home with your domain, and you should see your users.

# Maintaining the LDAP Database
OpenLDAP is very command-line intensive and the addPeople.ldif file was a one-time mass import, not a tool suitable for regular upkeep. For that, I recommend looking at [Wikipedia's list of LDAP software](https://en.wikipedia.org/wiki/List_of_LDAP_software) and specifically in the LDAP clients for your operating system. I am using LDAP Admin on a Windows 10 machine with good results so far. There are many choices and only you can decide what's best for your network.

Save the contents of addPeople.ldif somewhere safe in case it's needed for disaster recovery. As your directory grows and becomes more customized, periodic backups are a good idea. The `slapcat` command used to verify the contents is also a handy way to save an up-to-date plain text copy.

# Configuring LDAP Authentication for Applications
To get LDAP authentication to work, you'll need to do the following:
1. Create a user account either through mass import or with an admin tool.
1. Set a password for the user account with the admin tool or the `ldap_passwd` command-line tool.
1. Configure the application to use LDAP authentication.

Some applications will work by simply configuring the LDAP server parameters. Portainer is like this. Others, like Nextcloud, require activating a plug-in. Home Assistant is more effort still. Each one is unique. The application's documentation is your best source for information when it comes to configuring LDAP authentication.

While each application's configuration process is unique, the required parameters are generally the same.
1. LDAP server: An IP address or sometimes a DNS name can be used.
1. Port number: This is 389 for unencrypted LDAP.
1. Connect account credentials: This is the admin/password combination set up during install.
1. Base DN: This is where the search for users starts. It can be ou=People,dc=home or simply dc=home.
1. Select Attributes (or Filter): Choose a class of posixAccount and an attribute of uid for this.

Each application will behave a little differently, and it's important to refer to the application's documentation for configuration. In my experience, Nextcloud was extremely easy once the plug-in was activated. The LDAP user needs only to visit the web portal and log in. Portainer is easy as well. User creation is automatic, but there is an extra step of the administrator being required to assign roles to the new users. Home Assistant requires some serious digging into configuration files and even a shell script to handle the authentication step. It's possible, but not for the timid.

# Next Steps
Once you've added LDAP authentication to your Pi Cloud, there's not much to do but sit back and reflect on all you've accomplished. You could go back and tackle [DHCP](Serving-DHCP-Requests) if you skipped it, but otherwise, installation is done.

Of course, there will always be that shiny new app over at Docker Hub that you can't live without. Go ahead and install it. You've got the system to support almost any requirements.

# Summary
The purpose of adding a self-hosted git service is to provide an integration with Portainer and its ability to fetch stack compose YAML from a git repository. This is a completely optional step, and alternatives include using a publicly hosted git service like GitHub. If you choose to follow this document and install Gitea, by the end you will have:

* A git service capable of integrating with Portainer.
* Optional LDAP integration for authenticating users.

# Why Gitea?
Gitea fits well within the resource constrained environment that we've build on the Raspberry Pi. It's lightweight in features and its demad on hardware. It can also use a SQLite database backend, and it's available as a Docker container.

# Prerequisites
Before installing Gitea, there are a few things to consider.
* [Portainer](https://github.com/DavesCodeMusings/CloudPi/wiki/Installing-Docker-and-Portainer) needs to be installed and running for deploying Gitea and for integration with git.
* [OpenLDAP](https://github.com/DavesCodeMusings/CloudPi/wiki/Authenticating-Users-With-LDAP) is required if you plan to authenticate with LDAP.
* You should consider creating a separate `git` user account.

# Creating a git User Account
You can use the built-in `pi` account if you wish, but it's not difficult to set up a new user. Just run these two commands:

```
$ sudo useradd --create-home --home-dir /srv/git git
$ id git
```

The first command creates a new user with the next available user and group ID. The second command lets you see what that UID and GID are. On a Raspberry Pi with just the `pi` user configured so far, your `git` user will have a user ID and group ID of 1001, but it's good to double-check. Make note of the UID and GID, because you will need them later in the configuration. If you choose not to create a `git` user, and stick with the built-in `pi` user, your UID and GID will be 1000.

The first command also creates a home directory for the git user under the /srv hierarchy. If you plan on storing lots of things in your git repositories, you might want to use a separate storage device for /srv.

# Deploying Gitea as a Stack in Portainer
Portainer has a nice [blog post on using their stacks feature](https://www.portainer.io/blog/stacks-docker-compose-the-portainer-way). Refer to this to familiarize yourself with the process. Once you understand how it works, use the web editor to input the following YAML to define the gitea stack.

```
services:
    gitea:
        image: kunde21/gitea-arm:latest
        environment:
            - 'USER_UID=1001'
            - 'USER_GID=1001'
        hostname: gitea
        ports:
            - '3000:3000'
        restart: always
        volumes:
            - /etc/timezone:/etc/timezone:ro
            - /etc/localtime:/etc/localtime:ro
            - gitea:/data
            - /srv/git:/srv/git

volumes:
    gitea:
```

Notice the environment variables used to define the UID and GID of the `git` user that was created. Also take note of the volume specification for the `/srv/git` directory. This is were repository files will be stored.

# Creating a Repository for Portainer Stacks

# Integrating Portainer Stacks with the Repository

# Optional Configuration

## Configuring Webhooks with Portainer

## Configuring LDAP for Gitea Users

## Changing the Default Branch Name

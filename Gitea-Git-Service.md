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

# Setting Up Gitea
Getting Gitea up and running is a two step process. First, you must configure and run the container. Then you need to configure the application using the web interface.

## Deploying as a Stack in Portainer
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

Notice the environment variables used to define the UID and GID of the `git` user that was created. Also take note of the volume specification for the `/srv/git` directory. This is were repository files will be stored. Both can be adjusted to suit your needs.

## First Time Configuration
After successfully deploying the Gitea stack using Portainer, you'll need to customize the Gitea configuration. This is done with a web browser connecting to the Raspberry Pi hostname or IP address, and port 3000. For example: `http://raspi.home:3000`

There are many setting you can customize, but the important ones are as follows:
* Repository Root Path: /srv/git
* Git LFS Root Path: (delete path to disable)
* SSH Server Port: (delete port number to disable)
* Gitea Base URL: http://raspi.home:3000/

There's also an area for Administrator Account Settings. You should consider creating an admin user during the installation process so you don't have to do it as a separate step during the first login. You can create it using your own name or make a generic admin account like `pi`.

After the initial configuration is saved, Gitea will reload the web page. This will probably time out, forcing you to use the browser's refresh. But, once it comes back, you'll be automatically logged in as the admin user you created.

>### A note on disabling SSH
> Enabling git over SSH when the git server is running in a container involves a fair amount of extra work. Since git over HTTP is what Portainer uses for its stacks, and almost every major git client supports it, there's really no need for git over SSH.

# Creating a Repository for Portainer Stacks
After logging in as the admin user, you'll be able to create your first repository. For integration with Portainer, a name like `portainer-stacks` makes sense. If you've ever used a public git service like GitHub, you'll probably be able to figure it out. The big plus sign in the upper right corner is where you want to start.

A couple of things to note are: you must set the branch name to `master` due to a [current limitation in Portainer](https://github.com/portainer/portainer/issues/6002).

# Integrating Portainer Stacks with the Repository

# Optional Configuration

## Configuring Webhooks with Portainer

## Configuring LDAP for Gitea Users

## Changing the Default Branch Name

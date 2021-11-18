# Summary
The purpose of adding a self-hosted git service is to provide an integration with Portainer and its ability to fetch stack compose YAML from a git repository. This is a completely optional step, and alternatives include using a publicly hosted git service like GitHub. If you choose to follow this document and install Gitea, by the end you will have:

* A git service capable of integrating with Portainer.
* Optional LDAP integration for authenticating users.

# Why Gitea?
Gitea fits well within the resource constrained environment that we've build on the Raspberry Pi. It's lightweight in features, it can use a SQLite database backend, and it's available as a Docker container.

# Prerequisites
Before installing Gitea, you should consider creating a `git` user account. You can use the built-in `pi` account if you wish, but it's not difficult to set up a new user. Just run these two commands:

```
$ sudo useradd --create-home --home-dir /srv/git git
$ id git
```

The first command creates a new user with the next available user and group ID. The second command lets you see what that UID and GID are. On a Raspberry Pi with just the `pi` user configured so far, your `git` user will have a user ID and group ID of 1001, but it's good to double-check. Make note of the UID and GID, because you will need them later in the configuration.

If you choose not to create a `git` user, and stick with the built-in `pi` user, your UID and GID will be 1000.

# Deploying Gitea as a Stack with Portainer

# Creating a Repository for Portainer Stacks

# Integrating Portainer Stacks with the Repository

# Optional Configuration

## Configuring Webhooks with Portainer

## Configuring LDAP for Gitea Users

## Changing the Default Branch Name

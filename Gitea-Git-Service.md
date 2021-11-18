# Summary
The purpose of adding a self-hosted git service is to provide an integration with Portainer and its ability to fetch stack compose YAML from a git repository. This is a completely optional step, and alternatives include using a publicly hosted git service like GitHub. If you choose to follow this document and install Gitea, by the end you will have:

* A git service capable of integrating with Portainer.
* Optional LDAP integration for authenticating users.

# Why Gitea?
Gitea fits well within the resource constrained environment that we've build on the Raspberry Pi. It's lightweight in features and performs well without taxing the system. It can also use a SQLite database backend, and it's available as a Docker container.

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

The first command creates a new user with the next available user and group ID. The second command lets you see what that UID and GID are.

On a Raspberry Pi with just the `pi` user configured so far, your `git` user will have a user ID and group ID of 1001, but it's good to double-check. Make note of the UID and GID, because you will need them later in the configuration. If you choose not to create a `git` user, and stick with the built-in `pi` user, your UID and GID will be 1000.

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

There are a couple of things to note before you click create. First, you must set the branch name to `master` due to a [current limitation in Portainer](https://github.com/portainer/portainer/issues/6002). Second, you will have an easier time if you check the box to initialize the repository with a README and license file. You don't strictly need these files, but it's quicker to get started when there are files in a repository than it is when it's empty.

Once the repositor is created, you can start populating it with Docker Compose style stack definitions that can be pulled into container. Here's an example for Nginx:

```
services:
    nginx:
        ports:
            - '8888:80'
        restart: always
        image: nginx
        volumes:
            - /srv/html:/usr/share/nginx/html:ro
```

Use Gitea's web-based editor to create a new file in your repository. Name it `nginx-stack.yml` and paste in the contents shown above. Commit the file to the repository.

# Integrating Portainer Stacks with the Repository
Open up Portainer and navigate to the Stacks menu jut like you did when you deployed Gitea. This time however, you'll want to click on Git Repository option. You'll need the following information:

* Repository URL. Get this from Gitea. It's the URL used to clone a repository. For example: `http://raspi.home:3000/pi/portainer-stacks.git`
* Compose Path. Also from Gitea. It's the file name you stored in the repository. If you used the Nginx example, it's `nginx-stack.yml`
* Automatic Updates. This links Portainer and Gitea so when the stack file in the repository is updated, the stack is redeployed. Configuring it to use webhooks is really slick, but it requires some extra configuration.

Choose the access control that matches what you have set up and deploy the stack.

# Optional Configuration

## Configuring Webhooks with Portainer
If you're logged into Gitea as the owner of a repository, you can click on the settings (wrench icon) and select webhooks below that. You'll want to add a webhook and select Gitea as the type. After that, it's a matter of filling in some details.

* You'll need the URL. Get that from Portainer in the Stack Details. Just click the Copy Link button. It should look something like this: `https://raspi.home:9443/api/stacks/webhooks/640ef35f-55aa-4257-7faa-7952e6ca9d0d`, though the hex digits will be unique to your environment.
* If you're using SSL with Portainer (as show in the example URL above, you'll need to adjust the URL to use HTTP and the non-SSL port number. For example, `https://raspi.home:9443` becomes ``http://raspi.home:9000`. If you don't do this, you'll get an untrusted certificate error.
* The HTTP Method needs to be set to POST.
* The POST Content Type should be `x-www-form-encoded`.

Leave the rest set to their defaults and deploy the webhook. Use the Test Delivery feature of Gitea to verify everything is working as configured. For a final test, make a change to the `nginx-stack.yml` file using Gitea's web editor. Commit the change. If you do something obvious, like changing the port Nginx listens on, it will be easy to verify. Otherwise, look at the Nginx container's Created date-time stamp in Portainer to see if it was deployed after you made the change.

If everything is working, you can create more files in your Gitea `portainer-stacks` repository and link them with Portainer just like you did for Nginx.

## Configuring LDAP for Gitea Users
TODO

## Changing the Default Branch Name
TODO

## Fixing the Untrusted Certificate Problem for HTTPS Webhooks
TODO

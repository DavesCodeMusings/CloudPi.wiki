## Summary ##
This article lists some ways I'm planning to backup the data on my CloudPi. You can use this information as you see fit. If you want to do something different, that's okay. It's your data, you're responsible for it.

My idea for backing up data is to use an older Pi as a secondary device. Rather than running Docker apps and everything else, this secondary Pi will just keep copies of the files I don't want to lose.

**Do not rely on information in here. This is a work in progress. Nothing has been tested.**

## Understanding the Backup Procedures
TODO: Reference, Applied.

TODO: notes on setup: primary-pi, backup-pi. ssh-keys.

## Nextcloud

Nextcloud holds copies of files on my laptop that I don't want to lose of that I want to make available across all my devices. My primary concern is to have copies of those files. And those are stored in /srv/cloud. Nextcloud also keeps a database with metadata and configuration information. There is also configuration information stored in files. This is of secondary importance to me.

If something happens Nextcloud to the primary Pi and Nextcloud and all its data go missing, my recovery procedure would probably look like this:
1. Redeploy the Nextcloud container using the file-sharing.yml file.
2. Reconfigure Nextcloud using the web interface.
3. Re-sync the files from my laptop.

Because I'm using LDAP user accounts for authentication, the information in the Nextcloud is not that critical to me. But, the Nextclound documentation  does give instructions on how to save and restore the database contents, so I will build that into the process... just in case.

### Reference Procedure
The official documentation on Nextcloud backup is at:

https://docs.nextcloud.com/server/20/admin_manual/maintenance/backup.html

### Applied Procedure
Condensing the procedure outlined in the official documentation, I've got five basic steps. Putting in the correct paths for my Pi's setup, it looks like this:

1. Put Nextcloud in maintenance mode, using the Nextcloud command-line tool, occ.
2. Dump the contents of the SQLite3 database to a flat file.
3. Make a copy of the apps, configuration, and themes in /opt/docker/nextcloud
4. Make a copy of the database and user files stored in /srv/cloud
5. Take Nextcloud out of maintenance mode.

Here's what the commands look like for those steps:

```
docker exec -u www-data nextcloud php occ maintenance:mode --on
sqlite3 /srv/cloud/owncloud.db .dump >/srv/cloud/owncloud.db_`date -I`.dump
sudo rsync -avz /opt/docker/nextcloud root@backup-pi:/media/backup/primary-pi/opt/docker
sudo rsync -avz /srv/cloud root@backup-pi:/media/backup/primary-pi/srv
docker exec -u www-data nextcloud php occ maintenance:mode --off 
```

>The command `sqlite3 owncloud.db .dump >owncloud.db_`date -I`.dump` creates a file with a date code in it. Each day the command is run, it creates a new file. This can be a nuisance after a while without proper pruning. So in my case, I'm simply running `sqlite3 owncloud.db .dump >owncloud.db.dump` and overwriting the backup file each time.

## Home Assistant

### Reference Procedure
I found no official documentation on how to backup Home Assistant running in a Docker container. Everything references supervisor, which is a feature of the Home Assistant Raspberry Pi appliance. But, taking a cue from Nextcloud, it should just be a matter of dumping the database and backing up the data directory. The big difference is, there's no maintenance mode for Home Assistant. The closest thing would probably be to stop the Docker container.

### Applied Procedure
1. Stop Home Assistant container.
2. Dump the contents of the SQLite database to a flat file.
3. Backup the data in /opt/docker/homeassistant
4. Start the Home Assistant container.

```
docker stop homeassistant
sqlite3 /opt/docker/homeassistant/home-assistant_v2.db .dump >/opt/docker/homeassistant/home-assistant_v2.db.dump
sudo rsync -avz /opt/docker/homeassistant root@backup-pi:/media/backup/primary-pi/opt/docker
docker start homeassistant
```

## Mosquitto

### Reference Procedure
I found no information for backing up Eclipse Mosquitto. I'm not really surprised. Mosquitto is an MQTT message broker. Data is mostly passing through and not sticking around. The exception is persistent data in mosquitto.db (in the container's /mosquitto/data directory, bind mounted to /opt/docker/mosquitto/data.) This is probably where the MQTT 'retained topics' get stored.

The problem with mosquitto.db is it's not a regular SQL database and it can't be dumped to a flat file for backup. The only way to ensure mosquitto.db is not changing as it's being backed up is to stop the container.

And there's also the configuration file and password file in /mosquitto/config, but this is easy to backup, because it's essentially read-only information.

## Applied Procedure
1. Stop container.
2. Backup the config and data in /opt/docker/mosquitto
3. Start the container.  

```
docker stop mosquitto
sudo rsync -avz /opt/docker/mosquitto root@backup-pi:/media/backup/primary-pi/opt/docker
docker start mosquitto
```

## NodeRED

### Reference Procedure
There are plenty of sites with instructions for manual export and import of flows from the NodeRED application interface, but I found no official information about automated backups at the file-system level. I decided to apply the stop container, copy data, start container method. There does not appear to be a database, only some .json files.

### Applied Procedure
1. Stop NodeRED container.
2. Backup the data in /opt/docker/nodered
3. Start the NodeRED container.

```
docker stop nodered
sudo rsync -avz /opt/docker/nodered root@backup-pi:/media/backup/primary-pi/opt/docker
docker start nodered
```

## Samba

### Reference Procedure
TODO: media and public shares are read-only and don't need container to be stopped. shared is read-write and could need stopping

### Applied Procedure
rsync /srv/public, /srv/media
Stop container
rsync /srv/shared
Start container

```
sudo rsync -avz /srv/media root@backup-pi:/media/backup/primary-pi/srv
sudo rsync -avz /srv/public root@backup-pi:/media/backup/primary-pi/srv
docker stop samba
sudo rsync -avz /srv/shared root@backup-pi:/media/backup/primary-pi/srv
docker start samba
```

## Gitea
TODO: Stop, rsync, start

## Nginx
TODO: mostly read-only. just rsync it

## ESPHome
TODO: Stop, rsync, start? Does it persist anything???

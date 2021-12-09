## Summary ##
This article lists some ways to backup data on your CloudPi. You should always verify your backups. Do not rely on information in here.

## Nextcloud

### Reference Procedure
The documentation on Nextcloud's web site gives a procedure for backing up data. It's at:

https://docs.nextcloud.com/server/20/admin_manual/maintenance/backup.html

### Applied Procedure
1. Put Nextcloud in maintenance mode.
2. Dump the contents of the SQLite database to a flat file.
3. Backup the apps, configuration, and themes in /opt/docker/nextcloud
4. Backup the database and user data in /srv/cloud
5. Take Nextcloud out of maintenance mode.

```
docker exec -u www-data nextcloud php occ maintenance:mode --on
sqlite3 /srv/cloud/owncloud.db .dump >/srv/cloud/owncloud.db_`date -I`.dump
sudo rsync -avz /opt/docker/nextcloud root@backup-pi:/media/backup/primary-pi/opt/docker
sudo rsync -avz /srv/cloud root@backup-pi:/media/backup/primary-pi/srv
docker exec -u www-data nextcloud php occ maintenance:mode --off 
```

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


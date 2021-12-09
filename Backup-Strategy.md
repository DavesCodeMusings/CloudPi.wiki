## Summary ##
This article lists some ways to backup data on your CloudPi. You should always verify your backups. Do not rely on information in here.

## Nextcloud

### Reference Procedure
https://docs.nextcloud.com/server/20/admin_manual/maintenance/backup.html

### Reference Procedure Applied to CloudPi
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

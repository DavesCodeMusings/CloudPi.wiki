Before installing Docker Community Edition, there needs to be a place to store what containerized application users refer to as "persistent data". In brief, this is a directory on the Raspberry Pi that stores files that need to remain intact when the container stops, because they'll be used again when the container starts.

Since one of the containerized apps in this project is Nextcloud, a large majority of those persistent files will be documents and pictures and such synchronized from client devices. Even with a handful of clients, the demand for disk space will be high. Because of that, an external USB flash drive will be used for Docker persistent data.

You'll want to take care of this task before installing Docker and Portainer. If you haven't installed Ansible yet, that's okay. These steps are all manual. When it comes to destroying existing partitions, I'm not quite brave enough to do it automatically.

# Inserting and Identifying the Flashdrive

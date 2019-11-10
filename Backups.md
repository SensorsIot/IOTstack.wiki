Because containers can easily be rebuilt from docker hub we only have to back up the data in the "volumes" directory.

# Cloud Backups
## Dropbox-Uploader
This a great utility to easily upload data from your Pi to the cloud. https://magpi.raspberrypi.org/articles/dropbox-raspberry-pi. It can be installed from the Menu under Backups.
## rclone
This is a service to upload to Google Drive. The config is described [here]( https://medium.com/@artur.klauser/mounting-google-drive-on-raspberry-pi-f5002c7095c2). It can be installed from the Menu under Backups.

# Influxdb
`~/IOTstack/scripts/backup_influxdb.sh` does a database snapshot and stores it in ~/IOTstack/backups/influxdb/db . This can be restored with the help a script (that I still need to write)

# Docker backups
The script `~/IOTstack/scripts/docker_backup.sh` performs the master backup for the stack. 

This script can be placed in a cron job to backup on a schedule.
Edit the crontab with`crontab -e`
Then add `0 23 * * * ~/IOTstack/scripts/docker_backup.sh >/dev/null 2>&1` to have a backup every night at 23:00.

This script cheats by copying the volume folder live. The correct way would be to stop the stack first then copy the volumes and restart. The cheating method shouldn't be a problem unless you have fast changing data like in influxdb. This is why the script makes a database export of influxdb and ignores its volume. 

## Cloud integration
The docker_backup.sh script now no longer requires modification to enable cloud backups. It now tests for the presence of and enable file in the backups folder
### Drobox-Uploader
The backup tests for a file called `~/IOTstack/backups/dropbox`, if it is present it will upload to dropbox. To disable dropbox upload delete the file. To enable run `sudo touch ~/IOTstack/backups/dropbox`
### rclone
The backup tests for a file called `~/IOTstack/backups/rclone`, if it is present it will upload to google drive. To disable rclone upload delete the file. To enable run `sudo touch ~/IOTstack/backups/rclone`

Be sure to follow [this setup guide](https://medium.com/@artur.klauser/mounting-google-drive-on-raspberry-pi-f5002c7095c2) for rclone. When naming the service in `rclone config` ensure to call it "gdrive"

## Restoring a backup
The "volumes" directory contains all the persistent data necessary to recreate the container. The docker-compose.yml and the environment files are optional as they can be regenerated with the menu. Simply copy the volumes directory into the IOTstack directory, Rebuild the stack and start. 

# Added your Dropbox token incorrectly or aborted the install at the token screen

Make sure you are running the latest version of the project [link](https://github.com/gcgarner/IOTstack/wiki/Updating-the-Project)

`ls -al ~/`

![image](https://user-images.githubusercontent.com/46672225/68545218-9b7f1080-03d3-11ea-829b-654770c5449f.png)

remove the old token file if it exists

`rm ~/.dropbox_uploader`

rerun the dropbox uploader

`~/Dropbox-Uploader/dropbox_uploader.sh`

![image](https://user-images.githubusercontent.com/46672225/68545272-1c3e0c80-03d4-11ea-8585-f3eecae6d016.png)


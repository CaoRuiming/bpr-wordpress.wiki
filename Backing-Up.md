# Process

## Creating and Restoring a SQLDump Locally

To create a sqldump locally, run `make sql-backup` in the root project directory (the website docker containers must be running). This will save `backup.sql` to the root project folder.

To restore a local sqldump, make sure that there is a `backup.sql` in the root project folder and run `make sql-restore`.

The process for making and restoring sqldumps for production and staging servers, adapt the shell commands in `Makefile`. Production and staging do not run the website in Docker containers. You can find database login credentials in `wp-config.php`


Here is the command for making a sqldump on production:
```mysqldump -uwordpress -p<password_from_wp-config.php> --databases wordpress --skip-comments > backup.sql```


## Creating a DigitalOcean Droplet Backup
1. Navigate to the `bpr-wordpress-production-1` droplet
2. Navigate to snapshots
3. Take a live snapshot, and name it `bpr-wordpress-production-1-YYYYMMDD` with the current date
4. Delete the oldest snapshot
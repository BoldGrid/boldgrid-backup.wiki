As of BoldGrid Backup 1.9.0, a restoration script is included so that backups can be restored outside of WordPress. For example, if WordPress has crashed, the standard restoration script will not work as it relies on WordPress. The new restoration script allows backups to be restored in the event WordPress itself has been corrupted.


# Example commands:


**Help**
```
[user@host wp-content/boldgrid-backup]$ php cron/bgbkup-cli.php help

Usage: php bgbkup-cli.php <check|restore> [method=ajax|cli|pclzip|ziparchive] [zip=<path/to/backup.zip>]
```


**Check**
```
[user@host wp-content/boldgrid-backup]$ php cron/bgbkup-cli.php check

Info: No action taken.
```


**Restore using the last full backup made.**
```
[user@host wp-content/boldgrid-backup]$ php cron/bgbkup-cli.php restore

Starting restoration process...
Attempting to restore "https://domain.com" from backup archive file "/home/user/boldgrid_backup/backup.zip"...
Cannot reach the site URL; using standalone restoration process...
Attempting file restoration using PHP ZipArchive...
Success.
Attempting to restore database using PHP PDO...
Success.
```


**Restore using a specific zip file.**
```
[user@host wp-content/boldgrid-backup]$ php cron/bgbkup-cli.php restore zip=~/boldgrid_backup/backup.zip

Starting restoration process...
Attempting to restore "https://domain.com" from backup archive file "/home/tria42w1w496/boldgrid_backup/backup.zip"...
Cannot reach the site URL; using standalone restoration process...
Attempting file restoration using PHP ZipArchive...
Success.
Attempting to restore database using PHP PDO...
Success.

```
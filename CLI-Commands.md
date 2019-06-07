BoldGrid Backup includes several tools available to you from the command line. These include:
* [Site Check](#site-check)
* [Restore Backups](#restore-backups)

# Help

**Run the help command to display help/usage.**
```
[user@host wp-content/boldgrid-backup]$ php cli/bgbkup-cli.php help
Usage: php bgbkup-cli.php <check|restore> [log] [notify] [email=<email_address>] [method=<ajax|cli|pclzip|ziparchive>] [zip=<path/to/backup.zip>] [log_level=<(LOG_EMERG|LOG_ALERT|LOG_CRIT|LOG_ERR|LOG_WARNING|LOG_NOTICE|LOG_INFO|LOG_DEBUG)|(0-7)>]
```

# Site Check

`@since 1.10.0`

**Description**

Site Check is a feature that detects errors when WordPress runs. It can log the errors and it can email you a status report as well.

**Site Check vs. Site Health**

BoldGrid Backup's Site Check was actually developed during the same time that WordPress Core was developing their own _Site Health_ feature. BoldGrid Backup's Site Check has a few advantages over the similar WordPress Core feature.
1. It runs "outside" of WordPress. WordPress' _Site Health_ cannot catch all fatal errors, however, BoldGrid Backup's _Site Check_ can.
1. It can keep a running log of errors, so you have a historical record.
1. It gives _Site Health_ functionality for those users not ready to upgrade to WordPress 5.2
1. It includes recovery options. While WordPress' _Site Health_ alerts you of errors, BoldGrid Backup's _Site Check_ functionality can auto restore your website.

**Usage**

Site Check was designed to be configured within the BoldGrid Backup Settings page and then ran on an interval using cron. However, you can run Site Check manually from the command line.

Site Check includes several options:
* [Logging](#logging)
* [Email Notification](#email-notification)
* [Auto Recovery](#auto-recovery)

Performs a Site Check and reports status.
```
[user@host wp-content/boldgrid-backup]$ php cli/bgbkup-cli.php check
Info: No action taken.
```
**More Help**

[What to do when BoldGrid Backup Site Check fails](https://www.boldgrid.com/support/boldgrid-backup/what-to-do-when-boldgrid-backup-site-check-fails/)

[Using BoldGrid Backup Command Line Utilities](https://www.boldgrid.com/support/boldgrid-backup/using-boldgrid-backup-command-line-utilities/)

[Checking Your WordPress Core Files with WP-CLI](https://www.boldgrid.com/support/advanced-tutorials/checking-your-wordpress-core-files-with-wp-cli/)

## Logging

`@since 1.10.0`

A flag `log` can be passed to enable logging (to a file "bgbkup-cli.log" in the same directory as the utility).  The default log level is "LOG_NOTICE".
```
[user@host wp-content/boldgrid-backup]$ php cli/bgbkup-cli.php check log
```

## Log Levels

`@since 1.10.0`

Defines the level of logging in the utility, written to the "bgbkup-cli.log" log file.  It does not specify what level of errors/warnings raise when checking the site.

The log level default is "LOG_NOTICE", and can be set per-use by including a `log_level` argument in the command.

This argument uses log level constants in PHP core:

| Level | Integer | Description |
| :--- | :---: | :--- |
| LOG_EMERG | 0 | System is unusable.| 
| LOG_ALERT | 1 | Action must be taken immediately. |
| LOG_CRIT | 2 | Critical conditions. |
| LOG_ERR | 3 | Error conditions. |
| LOG_WARNING | 4 | Warning conditions. |
| LOG_NOTICE | 5 | Normal, but significant, condition. |
| LOG_INFO | 6 | Informational message. |
| LOG_DEBUG | 7 | Debug-level message. |

```
[user@host wp-content/boldgrid-backup]$ php cli/bgbkup-cli.php check log log_level=LOG_DEBUG
Info: No action taken.
```
```
[user@host wp-content/boldgrid-backup]$ cat cli/bgbkup-cli.log
2019-05-02 09:49:05 [INFO] Operational mode set to "check".
2019-05-02 09:49:05 [INFO] Chosen restoration method: "ziparchive".
2019-05-02 09:49:05 [DEBUG] Gathered information.
2019-05-02 09:49:06 [INFO] Info: No action taken.
```

## Email Notification

`@since 1.10.0`

An argument flag `notify` can be passed to enable email notification when the is a failed Site Check.  An email message is sent to the configured notification email address (from the BoldGrid Backup Settings), or a specified email address via command argument.

```
[user@host wp-content/boldgrid-backup]$ php cli/bgbkup-cli.php check log notify
```

```
[user@host wp-content/boldgrid-backup]$ php cli/bgbkup-cli.php check log notify email=user@example.com
```

## Auto Recovery

`@since 1.10.0`

A command argument `auto_recovery` can be passed set to either 0 or 1, which will trigger an automatic restoration from the last full backup archive if a Site Check has failed.

```
[user@host wp-content/boldgrid-backup]$ php cli/bgbkup-cli.php check auto_recovery=1
```

# Restore Backups

`@since 1.9.0`

As of BoldGrid Backup 1.9.0, a restoration script is included so that backups can be restored outside of WordPress. For example, if WordPress has crashed, the standard restoration script will not work as it relies on WordPress. The new restoration script allows backups to be restored in the event WordPress itself has been corrupted.

## Restore using the last full backup

```
[user@host wp-content/boldgrid-backup]$ php cli/bgbkup-cli.php restore

Starting restoration process...
Attempting to restore "https://domain.com" from backup archive file "/home/user/boldgrid_backup/backup.zip"...
Cannot reach the site URL; using standalone restoration process...
Attempting file restoration using PHP ZipArchive...
Success.
Attempting to restore database using PHP PDO...
Success.
```

## Restore using a specific zip file

Force a site restoration using a specific ZIP file.
```
[user@host wp-content/boldgrid-backup]$ php cli/bgbkup-cli.php restore zip=/home/user/boldgrid_backup/backup.zip
Starting restoration process...
Attempting to restore "https://domain.com" from backup archive file "/home/user/boldgrid_backup/backup.zip"...
Cannot reach the site URL; using standalone restoration process...
Attempting file restoration using PHP ZipArchive...
Success.
Attempting to restore database using PHP PDO...
Success.
```

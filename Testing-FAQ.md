# How to test pre_auto_update backups.
1. Make sure your Backup Settings are configured to backup prior to auto updates
1. delete_option( 'boldgrid_backup_last_backup' ); // Because of [this](https://github.com/BoldGrid/boldgrid-backup/blob/1.9.1/admin/class-boldgrid-backup-admin-core.php#L2565-L2571).
1. delete_option( 'cron' );
1. Edit a plugin and change the version to something prior
1. Click a few admin / front end pages to trigger the cron.
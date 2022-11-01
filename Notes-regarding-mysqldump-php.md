```
Jan 6, 2020
User reports issue in WordPress forums. Turns out problem with views.
https://wordpress.org/support/topic/backup-fails-because-of-some-database-error/



Jan 7, 2020
I created an issue
https://github.com/ifsnop/mysqldump-php/issues/185



Jan 9, 2020
I created a ticket for the .org issue:
https://github.com/BoldGrid/boldgrid-backup/issues/190

In order to allow views, we forked ifsnop/mysqldump-php and added support.
https://github.com/BoldGrid/mysqldump-php/commit/e9d009e543795069272d09ed5cb71a865a805522

When we did fork, latest fork was v2.8 on Oct 29, 2019
https://github.com/BoldGrid/mysqldump-php/tags

Within Total Upkeep, we included some updates to pull in boldgrid/mysqldump-php
https://github.com/BoldGrid/boldgrid-backup/commit/9097d1bebed8aea2ba13c1f8e13591816e07fe7f



Feb 11, 2020
ifsnop/mysqldump-php merged in our change:
https://github.com/ifsnop/mysqldump-php/commit/0931ad6b21f72e15c18a877400241d59720b4bd9


November 1, 2022
Latest ifsnop/mysqldump-php release is tag v2.9 on Apr 3, 2020
https://github.com/ifsnop/mysqldump-php/tags
and that release includes our change (see immediately above). Because that's the case, there's no need to have our fork any longer.
```
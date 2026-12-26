# Install Information

After Ghost is installed, head over to https://yourdomain.com/ghost/ to finish setup and create the admin account!

## Upgrading from MariaDB

Ghost 5+ only supports MySQL 8 in production, so this app now uses a pinned MySQL 8 image instead of MariaDB. Existing installations that already have a MariaDB data directory (`data/db`) must migrate their database before starting the new container, otherwise MySQL will not be able to read the old data files:

1. Stop the Ghost app in RunTipi and back up the app data directory.
2. Dump the existing database from the old container (use the `GHOST_DATABASE_PASSWORD` value from the app's `.env` file when prompted):
   ```
   docker exec -i ghostdb mysqldump -uroot -p --single-transaction --routines --triggers ghosttipi > ghost_backup.sql
   ```
3. Move the old MariaDB data directory out of the way (for example `mv data/db data/db.mariadb`) so MySQL initializes a fresh data directory.
4. Start the app once so the MySQL container creates the `ghosttipi` database and `tipi` user, then import the dump:
   ```
   docker exec -i ghostdb mysql -uroot -p ghosttipi < ghost_backup.sql
   ```
5. Restart the app and verify the site loads and Ghost reports no database errors. See the [official Ghost migration guide](https://forum.ghost.org/t/how-to-migrate-from-mariadb-10-to-mysql-8/29575) for details.

Fresh installs need no migration.
# A painless self-hosted Blog

Ghost is a powerful app for new-media creators to publish, share, and grow a business around their content. It comes with modern tools to build a website, publish content, send newsletters & offer paid subscriptions to members.

![Screenshot](https://ghost.org/images/home/posts_hu3b21debb17401a2115316debd8fe8fa5_467056_2000x0_resize_q100_h2_box_3.webp)
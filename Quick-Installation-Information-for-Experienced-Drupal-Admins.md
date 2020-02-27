# Quick Install Details for Experienced Drupal Admins

* Mukurtu installs exactly like Drupal but uses a custom install profile
* Mukurtu does not currently support PHP 7.3. PHP 7.2 is the current recommended version.
* Fill out your database details in `sites/default/settings.php` file before installation for best results

###  PHP settings
* Ideally `memory_limit = 256M`
* Consider raising `max_execution_time` above 30 seconds, especially if on a slower system or during installation. For production systems, `post_max_size` and `upload_max_filesize` should be raised to accommodate for media uploads.

### MySQL/MariaDB Settings
* Ideally `max_allowed_packet = 128M` or higher for production use. For testing with small content sets, 32M should work.
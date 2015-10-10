_With these optional modification you will add a security layer to your Evinrude install._

It's better to keep in the document root only these files/directories:
  * `evn_themes/`
  * `index.php`
  * `.htaccess`

Then it's needed to tell Evinrude where are the other directories, so make these configuration changes:
  * Set the right path for the `$system_folder` in the `index.php` file at line 26
  * Set the right path for the `$application_folder` in the `index.php` file at line 43
  * Set the right path for the `$config['evn_site_pages_folder']` in the `application/config/evinrude.php` file at line 50
  * Set the right path for the `$config['evn_site_plugins_folder']` in the `application/config/evinrude.php` file at line 51
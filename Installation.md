Currenlty there is no installation wizard, so the configuration needs to be set manually.

## Requirements
  * [PHP](http://www.php.net) 5+
  * _NO database needed_
  * Write access to the `system/cache/` folder to use the caching system

## Installation Process
  1. Get _Evinrude_ from the [download area](http://code.google.com/p/evinrude/downloads/list)
  1. Modify the $config`[`'base\_url'`]` value in `application/config/config.php` line 13
  1. Put your site's files in the `evn_site/_pages/` ([more info...](ContentFiles.md))
  1. Modify the default theme in the `evn_themes/default/` or add your theme in the `evn_themes/<YourThemeName>/` folder ([more info...](ThemeFiles.md))
  1. If needed modify the $config`[`'evn\_active\_theme'`]` value in `application/config/evinrude.php` line 17 to change the active theme
  1. Copy the files on your webserver
  1. Your site is ready to go!

## Advanced configuration
  * Some advanced options are stored in `/application/config/evinrude.php` (read the comments in the file for more info)
  * You can also use dynamic plugins, more info [here](Plugins.md)
  * If you want to use mod\_rewrite to have nice urls, check this page: http://codeigniter.com/wiki/mod_rewrite/
  * To add another security layer, consider to follow the [security best practices](SecurityBestPractices.md)
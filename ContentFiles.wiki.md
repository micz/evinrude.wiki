Your content files are stored in the `evn_site/_pages/` folder.

They contains the site content and the directory structure that represents your site.

You can define folders and subfolders (containing at least an index.html or an index.php file) or only files. The files must be .php or .html file. You can use [template vars](TemplateVars.md) to set values to variables to be used in the template files.

The requested url structure is reflected to the directories structure of your content files, as described below, searching in order for a .php file, a .html or a subdir (first for an index.php, then for index.html).

| **URL** | **Path Search** |
|:--------|:----------------|
| _yoursite.com_ |(1) `evn_site/_pages/index.php`|
|         |(2) `evn_site/_pages/index.html`|
| _yoursite.com/test_ |(1) `evn_site/_pages/test.php`|
|         |(2) `evn_site/_pages/test.html`|
|         |(3) `evn_site/_pages/test/index.php`|
|         |(4) `evn_site/_pages/test/index.html`|
| _yoursite.com/test/sub_ |(1) `evn_site/_pages/test/sub.php`|
|         |(2) `evn_site/_pages/test/sub.html`|
|         |(3) `evn_site/_pages/test/sub/index.php`|
|         |(4) `evn_site/_pages/test/sub/index.html`|

<br />
### Reserved Files
The following files are reserved.
| **File** | **Usage** | **Notes** |
|:---------|:----------|:----------|
| _`_`sidebar.php_ | It stores the sidebar contents  | from version 1.2 |

<br />
### Reserved Paths
The following paths are reserved, so a content file, if present, will not be loaded.
| **Path** | **Usage** | **Notes** |
|:---------|:----------|:----------|
| _/error_ |Used to serve the 404 error page|any version|
| _/js_    |It's a real folder used to store application wide js files|from version 1.1|
| _/ajax_  |It's the reserved path for all the plugins ajax calls|from version 1.1|
| _/admin_ |It's the reserved path for the admin dashboard. <br /> Customizable in application\config\evinrude.php with the variabile `$config['evn_admin_path']`.|from a future version|

### Notes
  * The first directory level _yoursite.com/subdir_ cannot start with a `_` like _yoursite.com/`_`wrong_
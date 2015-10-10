## Description
This plugin lets the user define a redirect URL for a given path.

Given that the plugin has been activated in the `/redirect` path, you can define a `google` keyword, so the `http://yoursite.com/recirect/google` will redirect the user to your defined url `http://www.google.com`.

## Configuration
Simply add to the `permalink.txt` file, located in the plugin folder, a line for each redirect, like the one showed below, that works for the example given before:
```
::google::http://www.google.com
```
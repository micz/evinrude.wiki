The optional `config.php` file located in the plugin folder is used to store the plugin configuration.

All the options are stored in the `$config` array.

```
$config['test']='A variable';
```

To use the configuration, it must be loaded with the `load_config()` plugin function.<br />
Then, the configuration is stored in the `$config` plugin property.

```
echo $this->config['test'];
```
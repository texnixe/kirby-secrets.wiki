### Force load plugins

The `$plugin_name` is the plugin folder name:

```php
kirby()->plugin($plugin_name);
```

It will only run once, not again by the core.
### Check if a plugin has been loaded

```php
if( kirby()->plugin('modules') ) {
  echo 'The Modules plugin has been loaded';
}
```

**Be aware:** If the plugin exist, but has not been loaded it will force load it and return `true` if exists.
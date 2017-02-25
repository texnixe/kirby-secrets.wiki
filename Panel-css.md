## Multiple panel css

Instead of using `c::set` it's also possible to use the registry to add the option. It's also possible to use multiple css files. To do that just add them as array instead of a string.

Adding multiple css files can be good when having a custom css file and also a css file from a plugin.

```php
kirby()->set('option', 'panel.stylesheet', array(
  'assets/plugins/my-plugin/css/panel.css',
  'assets/css/panel.css'
));
```

**Read more about panel css:** https://getkirby.com/docs/developer-guide/panel/css
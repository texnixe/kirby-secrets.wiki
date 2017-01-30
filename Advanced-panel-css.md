In Kirby it's possible to add a Panel css file, for customizing the panel or the login form:

https://getkirby.com/docs/developer-guide/panel/css

## Advanced usage of panel css

It's possible use the registry to register the option. It's also possible to use multiple css files. Just add them as array instead of a string.

It can be good when having for example a custom css file and also need to add a css file from a plugin.

```php
kirby()->set('option', 'panel.stylesheet', array(
  'assets/plugins/my-plugin/css/panel.css',
  'assets/css/panel.css'
));
```
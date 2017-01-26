In Kirby it's possible to use Panel hooks, for example when saving or updating a page:

https://getkirby.com/docs/developer-guide/plugins/registry

## Custom hooks

Maybe a hook is missing or you need a custom one for your plugin. Let's have a look at how it's done.

**Add** a hook where you want the action to happend:

```php
kirby()->hook('my_hook', function($arg1, $arg2) {
  echo $arg1;
  print_r($arg2);
});
```

**Trigger** the hook when you want the action to happend:

```php
kirby()->trigger('my_hook', array('Argument 1', array('item' => 'Argument2')));
```
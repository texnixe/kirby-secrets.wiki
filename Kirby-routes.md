## Undocumented syntax

For plugins I always use this syntax. It's quite common but yet it's not a part of the Kirby docs.

```php
kirby()->routes(array(
  array(
    'pattern' => 'my/awesome/(:any)',
    'action'  => function($uid) {
      echo $uid;
    }
  )
));
```

If you prefer using [`c::set()`](https://getkirby.com/docs/developer-guide/advanced/routing) or [`$kirby->set()`](https://getkirby.com/docs/developer-guide/plugins/registry), you can use these as well.
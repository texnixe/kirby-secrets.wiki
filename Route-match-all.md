## Match all

```php
kirby()->routes(array(
  array(
    'pattern' => '(.+)',
    'action' => function($uri) {
      echo $uri;
    }
  )
));
```

When [a bug](https://github.com/getkirby/kirby/issues/368) is solved you could probably use `(:all)` instead:

**Related:** https://forum.getkirby.com/t/routes-prevent-nesting-from-hell/3304
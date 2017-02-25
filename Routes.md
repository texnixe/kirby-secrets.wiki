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

## Return the error page the correct way

You probably often write `site()->visit('error')` but that does not respect the Kirby error option. Instead the best solution is this:

```php
kirby()->routes(array(
  array(
    'pattern' => 'some/error/url',
    'action'  => function() {
      return site()->visit(site()->errorPage());
    }
  )
));
```

## Break a route

In the [docs](https://getkirby.com/docs/developer-guide/advanced/routing) it says that you can use `return false;` to break a route. While that is possible there is a more brilliant way to do it.

```php
kirby()->routes(array(
  array(
    'pattern' => 'some/page',
    'action'  => function() {
      return new Response('You have an error!', 'html', 404);
    }
  )
));
```

You can even use a snippet together with the response object, like this:

```php
return new Response(snippet('error-message', [], true), 'html', 404);
```

**Source:** https://forum.getkirby.com/t/how-do-you-prefer-to-break-a-route/6518/1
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
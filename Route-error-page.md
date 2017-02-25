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
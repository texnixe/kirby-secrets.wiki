Kirby has routes but the fields also have their own routes. Below is a stripped down field that shows how to work with routes in fields.

```php
class BoilerField extends BaseField {
  public function routes() {
    return array(
      array(
        'pattern' => 'ajax/(:any)/(:any)',
        'method'  => 'get',
        'action' => function($var1, $var2) {
          return response::json( array( $var1, $var2 ) );
        }
      )
    );
  }
}
```

### Url format

When the route is setup in the field you can test it by visiting the url for it. Change the domain to your domain. Replace `[PAGE_ID]` with for example `projects/project-a`. Replace `[BLUEPRINT_KEY]` with for example `text` and `[FIELD_NAME]` with `textarea`.

```text
https://example.com/panel/pages/[PAGE_ID]/field/[BLUEPRINT_KEY]/[FIELD_NAME]/ajax/var1/var2
```

**Note**

Personally I prefer to use the `kirby()->routes()` function even for fields, because I find them more simple and reliable.

**Source**

https://forum.getkirby.com/t/routing-in-custom-form-field/3101/7
## Get all the registered blueprints

Especially for plugins it can sometimes be useful to be able to get all the blueprints. Let's see how that is done.

```php
$blueprints = kirby()->get('blueprint');
print_r($blueprints);
```
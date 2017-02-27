When making a field, it is sometimes needed to get the field object from another field. It's not super simple, but it's possible.

**First in the field file**

```php
use Kirby\Panel\Models\Page\Blueprint;
```

**Inside your field**

In this case I use the `default` blueprint. Then I print the `label` in the `text` field. 

```php
$blueprint = new Blueprint('default');
$fields = $blueprint->fields(null);

print_r($fields->text()->label());
```

**Source**

https://forum.getkirby.com/t/get-panel-field-object-from-another-field-within-a-field/3758
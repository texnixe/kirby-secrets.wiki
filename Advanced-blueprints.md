## Get all the registered blueprints

Especially for plugins it can sometimes be useful to be able to get all the blueprints. Let's see how that is done.

```php
$blueprints = kirby()->get('blueprint');
print_r($blueprints);
```

**Source:** https://forum.getkirby.com/t/get-the-blueprint-in-the-a-panel-field-from-another-page/4877/5

## Field readonly

In your blueprint this is possible:

```text
readonly: true
```

More complete:

```text
fields:
  text:
    label: Text
    type:  textarea
    readonly: true
```
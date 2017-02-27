Maybe you are creating a field that looks like this:

**Blueprint**

```text
fields:
  my_field:
    label: My field
    type: myfield
    template: A template name
```

**Inside the field**

This will probably **NOT** work well, because `template` is already used by the panel.

```php
echo $field->template();
```

This will however work:

```php
echo $field->__call('template', null);
```

**Source**

https://forum.getkirby.com/t/best-practice-for-blueprint-options-in-plugins/4278/7
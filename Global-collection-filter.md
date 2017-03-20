Sorry to disapoint, there is no feature called "Global collection filter". However, it's possible to get really close to creating one.

### Global filter

```php
page::$methods['realChildren'] = function($page) {
  return $page->children()->filterBy('intendedTemplate', 'not in', ['modules', 'revision']);
};
```

### Call

In your template call it like this:

```php
<?php foreach($page->realChildren() as $child) : ?>
  <?php echo $child->title(); ?>
<?php endforeach; ?>
```

### Pitfalls

- It will not work on collections.
- You can't name it `children` because then it will still use the native `children` method.

**Source**

https://forum.getkirby.com/t/global-filters-run-it-before-template-loads/6976/4
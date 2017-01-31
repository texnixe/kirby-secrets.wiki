## If is collection

Here is how to check if an object is a collection.

### If statement

```php
if(is_a($collection, 'Collection')) {
  return true;
}
```

### As a function

```php
function isCollection($collection) {
  if(is_a($collection, 'Collection')) {
    return true;
  }
}

if(isCollection($collection)) {
  echo 'Collection';
}
```

**Source:** https://forum.getkirby.com/t/check-if-the-object-is-a-page-or-collection/6464
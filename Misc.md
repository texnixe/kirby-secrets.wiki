
## str::replace() alternative

It's nice to be able to search replace with key/value pair. The toolkit does NOT provide such a function, but PHP does.

**Solution:**

```php
$string = strtr($string,
  array(
    'Search for this' => 'Replace with this',
    'Search something else' => 'Replace with something else'
    )
);
```

## Get panel root url

To get the panel root url from inside a field, do this:

```php
echo panel()->urls()->index();
```

## Get panel root uri

Not sure if it will work in all cases but it returns `panel` if not changed:

```php
echo str_replace(kirby()->urls()->index() . '/', '', panel()->urls()->index());
```
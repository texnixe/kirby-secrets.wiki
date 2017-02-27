This is **NOT** working:

```php
if($page->parents()) {
  echo 'Has parents';
}
```

It needs to be done like this:

```php
if($page->parents()->toArray()) {
  echo 'Has parents';
}
```

**Source**

https://forum.getkirby.com/t/if-has-parents/4874/3
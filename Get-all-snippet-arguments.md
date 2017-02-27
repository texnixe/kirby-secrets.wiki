When using a snippet it's often needed to send arguments to it. Sometimes it can even be good to get all arguments. 

There are two ways to do this, use an array or use a "secret" PHP function.

## The old way

**Pitfalls**

- More code in the snippet call is needed.
- You need to know what the argument key is. 

**Template**

```php
snippet('my-snippet', ['args' => ['car' => true, 'boat' => false]]);
```

**Snippet**

```php
print_r($args);
```

**Results**

```text
array(
  'car'  => true
  'boat' => false
)
```

## The new way

**Template**

You don't need an array here which makes the snippet call shorter.

```php
snippet('my-snippet', ['car' => true, 'boat' => false]);
```

**Snippet**

```php
print_r(get_defined_vars()['_data']);
```

**Results**

```text
array(
  'car'  => true
  'boat' => false
)
```
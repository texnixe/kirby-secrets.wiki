Working with field assets are covered well in the documentation but there are some secrets left out.

### Dynamic assets

For panel fields, you normally add the assets in your class like this:

```php
static public $assets = array(
  'css' => array('style.css'),
  'js' => array('script.js'),
);
```

The problem with it is that you can't change the name of the asset depending on a variable or condition.

#### Solution

Let's say we want to add a color config value with `c::set('my.plugin.color', 'red');`.

First we need to define a `$assets` variable in the class:

```php
class MyField extends BaseField {
  static public $assets;
}
```

Below the class we can add things to it:

```php
MyField::$assets = array(
  'css' => array('style.' . c::get('my.plugin.color') . '.css'),
  'js' => array('script.js'),
);
```

A downside to this is that we can't add the assets inside the class with this solution.

**Source + issue:** https://github.com/getkirby/panel/issues/1058
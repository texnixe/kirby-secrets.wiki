Field controllers can be used to separate the route from the logic it contains.

### Field

Here is a field that I've shorten down just to show how to use field controllers. It only contains the route. The `action` is important because instead of adding logic, we add a function name as a string.

This file is called `boilertext.php`.

```php
class BoilertextField extends BaseField {
	public function routes() {
		return array(
			array(
				'pattern' => 'ajax/(:any)/(:any)',
				'method'  => 'get',
				'action' => 'fromController'
			)
		);
	}
}
```

### Controller

This file needs to be called `controller.php` and placed in the field folder. The name of this class also needs to match your field. In this case I match is with `BoilertextField` and just add `Controller` to it.

The `$var1` and `$var2` comes from the both `(:any)` in the field route.

```php
class BoilertextFieldController extends Kirby\Panel\Controllers\Field {
	public function fromController($var1, $var2) {
		return 'FROM CONTROLLER ' . $var1 . ' ' . $var2;
	}
}
```

**Source**

https://github.com/molocLab/kirby-calendar-board/blob/master/fields/calendarboard/controller.php
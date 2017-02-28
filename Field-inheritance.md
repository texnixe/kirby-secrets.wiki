When building a field based on another field it can sometimes be needed to get the previous generated output.

It's possible to "inherit" the content by using `parent::content()` in this case.

```php
class myfieldField extends TextareaField {
  public function content() {
    $inherit_content = parent::content();
    return $inherit_content . ' more content';
  }
}
```

**Source**

https://forum.getkirby.com/t/field-inherit-from-parent-in-extended-class/4231
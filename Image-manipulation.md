Kirby is based on [SimpleImage](https://github.com/claviska/SimpleImage). It means that you can use SimpleImage functions directly to make more advanced image manipulations than Kirby uses.

## Crop position top

As of today you can't specify a crop position with the Kirby thumb function [#99](https://github.com/getkirby/toolkit/issues/99), but it's possible to build your own.

```php
$simpleimageObject = new abeautifulsite\SimpleImage($image_path);
$simpleimageObject->thumbnail(150, 300, 'top')->save($thumb_path);
```

If you don't want to build it yourself there is a plugin for it called [Kirby Crop Top](https://github.com/jenstornell/kirby-crop-top).

There are many more things you can to. [Read more on SimpleImage docs](https://github.com/claviska/SimpleImage).
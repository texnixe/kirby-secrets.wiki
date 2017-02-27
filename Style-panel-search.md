The panel search box can be hard to read. This is the way to style it white:

**config.php**

```php
c::set('panel.stylesheet', 'assets/css/panel.css');
```

**panel.css**

```css
.search-input {
  background-color: white;
}
.search:after {
  border-bottom-color: white
}
.search-section li.active a, .search-section li:hover a {
  color: white;
  background-color: rgba(255, 255, 255, .2);
}
```

**Sources**

https://forum.getkirby.com/t/share-your-custom-panel-css/5298/5
https://github.com/getkirby/panel/issues/1014
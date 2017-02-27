To style the panel login form you can do this:

**config.php**

```php
c::set('panel.stylesheet', 'assets/css/panel.css');
```

**panel.css**

It will add a logo image and a "Powered by The company" to your form.

```css
body.login .form:before {
  content: '';
  height: 150px;
  width: 100%;
  margin-bottom: 1.5em;
  display: block;
  background: #fff url('../images/logo.svg') center no-repeat;
  background-size: contain;
}
body.login .form::after {
  color: #999;
  content: 'Powered by The company';
}
body.login .form .btn-submit {
  margin: 0 0 1.5em 0;
}
body.login .form fieldset.buttons-centered {
  border-bottom: 1px solid #ccc;
}
```

**Source**

https://forum.getkirby.com/t/share-your-custom-panel-css/5298/8
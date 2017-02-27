In some cases it might be needed to match everything, but exclude something from that match.

In the case below I match everything `(.*)` but exclude the assets folder from that match `(?!assets)`.

```php
kirby()->routes(array(
  array(
    'pattern' => '(?!assets)(.*)',
    'action'  => function($uid) {
      echo $uid;
    }
  ),
));
```

*I'm not an regex expert in any way so there might be room for improvement. Just edit this wiki post if needed.*
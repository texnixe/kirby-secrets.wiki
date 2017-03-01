### Get next collection of pages

What we want here is an interval of pages and if it reaches the end of the collection, start over until the limit is reached.

**Look at this list of pages:**

```text
project-a
project-b
project-c
project-d //The current page
project-e
```

**Result should be a collection like this (limit set to 4):**

```text
project-e
// End of collection. Starts over to fill the limit.
project-a
project-b
project-c
```

**Page method**

```php
page::$methods['collectionRotator'] = function($page, $args) {
  $collection = $page->siblings()->sortBy('sort', 'asc');

  $offset  = $collection->indexOf($page)+1;
  $items = $collection->offset($offset)->limit($args['limit']);
  $remainder = $collection->limit($args['limit']-$items->count());

  $collection = new Pages();
  $collection->add($items)->add($remainder);
  return $collection;
};
```

**Usage**

```
foreach($page->collectionRotator(['limit' => 4]) as $child) {
  echo $child->title();
}
```

**Source:** https://forum.getkirby.com/t/filter-interval-of-pages/5893
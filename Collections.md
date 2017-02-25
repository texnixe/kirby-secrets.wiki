## If is collection

Here is how to check if an object is a collection.

### If statement

```php
if(is_a($collection, 'Collection')) {
  return true;
}
```

**Source:** https://forum.getkirby.com/t/check-if-the-object-is-a-page-or-collection/6464

## Get next collection of pages

What we want here is a interval of pages and if it reaches the end of the collection, start over until the limit is reached.

**Look at this list of pages:**

```text
project-a
project-b
project-c
project-d //The current page
project-e
```

**Result should be a collection like this (limit set to 3):**

```text
project-e
project-a
project-b
```

**Code**

```php
$limit = 3;
$collection = $page->siblings()->sortBy('slug', 'asc');

$offset  = $collection->indexOf($page)+1;
$items = $collection->offset($offset)->limit($limit);
$remainder = $collection->limit($limit-$items->count());

$collection = new Pages();
$collection ->add($items);
$collection ->add($remainder);
print_r($collection);
```

**Source:** https://forum.getkirby.com/t/filter-interval-of-pages/5893
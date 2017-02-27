**Structure**

Let's say we want to get `projects` if we are at `projects`, `project-b` and `some-subpage`. That's what we call a root page in this example.

```text
home
  projects
    project-a
    project-b
      some-subpage
```

**Function**

```php
function rootParent($page) {
  if($page->depth() == 1 && ! $page->isHomePage()) {
    return $page;
  }
  return $page->parents()->last();
}
```

**Snippet**

If root page is set, print the title.

```php
$root_parent = rootParent($page);
if($root_parent) {
  echo $root_parent->title();
}
```

**Source**

https://forum.getkirby.com/t/get-root-page-of-child/3295/5
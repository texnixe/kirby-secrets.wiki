For structure fields it's possible to add a `modalsize` value. It's there to make a larger or smaller structure modal box.

```text
fields:
  my_structure:
    label: My structure
    type: structure
    modalsize: medium
    [...]
```

As default the modalsize will be `medium` so the above does not make any difference.

These will make a difference:

**Small**

```text
modalsize: small
```

**Large**

```text
modalsize: large
```

**Source**

[Kirby Courses - 10 Tips & Hidden Features](https://www.youtube.com/watch?v=YjbbcKWOLs8)
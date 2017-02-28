If you are in the Panel and click on an image you will see a url like this:

```text
https://example.com/content/1-projects/1-project-a/folding-rule.jpg
```

If you change the sort order of the pages you can't access the image by this url anymore.

However there is a secret redirected url that you can use. Remove `content` and the sorting number prefix on all the pages in the hierarchy, in the url.

```text
https://example.com/projects/project-a/folding-rule.jpg
```

This url will not work as `200` but as a `302`, temporary redirect.

**Note**

I'm personally not too fond of "magic" redirects that I did not ask for, but in this case I understand why it can be useful.

**Source**

[Kirby Courses - 10 Tips & Hidden Features](https://www.youtube.com/watch?v=YjbbcKWOLs8)
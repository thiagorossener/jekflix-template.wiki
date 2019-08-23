# Creating a post

You can create posts manually or use the `initpost.sh` script to generate new posts automatically.

To do so, in your project directory, just run:

```
./initpost.sh -c "Your Post Title"
```

The new file will be created in `_posts` with the format `YYYY-MM-DD-your-post-title.md`.

# Front Matter properties

If you don't know what it is, check the Jekyll [documentation](https://jekyllrb.com/docs/front-matter/).

Below is a full list of front matter properties used in the template:

#### `paginate`

Type: *boolean*

To break your post into pages, set the property `paginate` to `true` and use the divider `--page-break--` where you want to break it.

Example:

```markdown
# 2019-08-20-ten-skills-you-need-to-have-to-become-a-good-developer.md
---
...
paginate: true
...
---

Skill 1

--page-break--

Skill 2
```

It would look like:

![Paginated Page Screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566430021/paginated-page-screenshot_zx4xjn.jpg)
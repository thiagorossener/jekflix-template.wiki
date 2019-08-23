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

#### `date`

Type: *datetime*

```yaml
# _posts/2019-08-22-example.md
---
...
date: 2019-05-16 23:48:05
...
---
```

#### `layout`

Type: *string*

```yaml
# _posts/2019-08-22-example.md
---
...
layout: post
...
---
```

#### `title`

Type: *string*

```yaml
# _posts/2019-08-22-example.md
---
...
title: Welcome to the desert of the real
...
---
```

#### `subtitle`

Type: *string*

```yaml
# _posts/2019-08-22-example.md
---
...
subtitle: Lorem ipsum dolor sit amet, consectetur adipisicing elit.
...
---
```

#### `description`

Type: *string*

```yaml
# _posts/2019-08-22-example.md
---
...
description: >-
  Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
  tempor incididunt ut labore et dolore magna aliqua.
...
---
```

#### `image`

Type: *url*

```yaml
# _posts/2019-08-22-example.md
---
...
image: https://res.cloudinary.com/dm7h7e8xj/image/upload/v1559821647/theme6_qeeojf.jpg
...
---
```

#### `optimized_image`

Type: *url*

```yaml
# _posts/2019-08-22-example.md
---
...
optimized_image: https://res.cloudinary.com/dm7h7e8xj/image/upload/c_scale,w_380/v1559821647/theme6_qeeojf.jpg
...
---
```

#### `category`

Type: *string*

```yaml
# _posts/2019-08-22-example.md
---
...
category: blog
...
---
```

#### `tags`

Type: *list*

```yaml
# _posts/2019-08-22-example.md
---
...
tags:
  - welcome
  - blog
...
---
```

#### `author`

Type: *string*

```yaml
# _posts/2019-08-22-example.md
---
...
author: thiagorossener
...
---
```

#### `paginate`

Type: *boolean*

To break your post into pages, set the property `paginate` to `true` and use the divider `--page-break--` where you want to break it.

Example:

```yaml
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
The website settings can be found in the `src/yml`.

# Site

The general settings can be found in the `site.yml` file (add link here).

#### `name (string)`

The website name will appear in several places, the most important one is at the header.

Example:

```yaml
# site.yml
name: Jekflix
```

#### `title (string)`

The website title is used for SEO purposes and set the home page title.

Example:

```yaml
# site.yml
title: Jekflix | A blog theme for Jekyll
```

#### `description (string)`

The website description is used for SEO purposes only.

Example:

```yaml
# site.yml
description: Jekflix is a template for Jekyll inspired by Netflix and made by Thiago Rossener.
```

#### `tags (list)`

The website tags are used as keywords for SEO purposes.

Example:

```yaml
# site.yml
tags:
  - blog
  - template
  - jekyll
  - theme
  - netlify
```

#### `email (string)`

The email is used for the Contact page. Leave it blank in case you don't want a Contact page.

Example:

```yaml
# site.yml
email: youremail@xyz.com
```

#### `disqus_username (string)`

Set your [Disqus](https://disqus.com) username to add comments to your posts. Leave it blank if you don't want enable comments.

Example:

```yaml
# site.yml
disqus_username: disqus_username
```

#### `show_hero (boolean)`

Show/hide hero in the home page. It accepts the values `true` or `false`.

Example with hero:

```yaml
# site.yml
show_hero: true
```

![Home page with hero screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566477681/page-with-hero-screenshot_ixyjzp.jpg)

Example without hero:

```yaml
# site.yml
show_hero: false
```

![Home page without hero screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566477862/page-without-hero-screenshot_gobnva.jpg)

# Social

The social settings can be found in the `social` file (add link here). Social media icons appear in the footer of every page.

#### `github_username (string)`

Set the GitHub username for the website.

```yaml
# social.yml
github_username: github_username
```

#### `facebook_username (string)`

Set the Facebook username for the website.

```yaml
# social.yml
facebook_username: facebook_username
```

#### `twitter_username (string)`

Set the Twitter username for the website.

```yaml
# social.yml
twitter_username: twitter_username
```

#### `instagram_username (string)`

Set the Instagram username for the website.

```yaml
# social.yml
instagram_username: instagram_username
```

#### `linkedin_username (string)`

Set the LinkedIn username for the website.

```yaml
# social.yml
linkedin_username: linkedin_username
```

#### `medium_username (string)`

Set the Medium username for the website.

```yaml
# social.yml
medium_username: medium_username
```

# Theme

The theme settings can be found in the `theme.yml` file (add link here).

#### `themeColor (hexadecimal)`

Default: ![#ff0a16](https://placehold.it/15/ff0a16/000000?text=+) `#FF0A16`

```yaml
# theme.yml
themeColor: "#ff0a16"
```

#### `primaryDark (hexadecimal)`

Default: ![#141414](https://placehold.it/15/141414/000000?text=+) `#141414`

```yaml
# theme.yml
primaryDark: "#141414"
```

#### `accentDark (hexadecimal)`

Default: ![#ffffff](https://placehold.it/15/ffffff/000000?text=+) `#FFFFFF`

```yaml
# theme.yml
accentDark: "#ffffff"
```

#### `lightGray (hexadecimal)`

Default: ![#f2f2f2](https://placehold.it/15/f2f2f2/000000?text=+) `#F2F2F2`

```yaml
# theme.yml
lightGray: "#f2f2f2"
```

#### `texts (hexadecimal)`

Default: ![#333333](https://placehold.it/15/333333/000000?text=+) `#333333`

```yaml
# theme.yml
texts: "#333333"
```

# Posts

# Advanced
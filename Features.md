_Jekflix Template 2.0_ comes with new features to help you create/edit/share content and provide a nice experience for visitors.

## Live Search

Located in the top right corner of the template, the search component looks for post titles, categories and tags. It's a simple search for static websites.

![Search Box Screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566426001/search-screenshot_sc5edu.jpg)

## Estimated Reading Time

Every post shows an estimated reading time above its title, the minutes are calculated based on an average reader speed.

![Estimated Reading Time Screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566426097/minutes-to-read-screenshot_akvu69.jpg)

## Reading Progress Bar (optional)

It also shows a reading progress bar based on the reading time and the scroll position in the page.

![Reading Progress Bar Screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566425470/progress-bar-screenshot_gem7xb.jpg)

You can show/hide the time bar by switching the property `show_time_bar` between `true` or `false` in the `posts.yml` file (add link here).

Example:

```yaml
# posts.yml
show_time_bar: true
```

## "New Post" tag

For posts released up to 7 days before the current date, a tag where reads "New Post" is attached to them in the home page.

![New Post Tag Screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566425920/new-post-tag-screenshot_nyuycr.jpg)

## Load images on demand

To improve performance in the home page, only the posts above the fold are loaded initially. The next posts are loaded when scrolling down as needed.

![Loading Screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566426573/loading-screenshot_akchmx.jpg)

## Push Menu

The template menu is hidden by default and pushes the content to the right when open.

![Menu Screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566426941/menu-screenshot_qsoz1z.jpg)

## SVG icons

All icons used in the template are SVGs, providing a nice look for every resolution.

![Template Icons](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566427250/icons-screenshot_uhk80e.jpg)

## Shell script to create posts

A script named `initpost.sh` (add link here) is provided to make it easier to create posts by command line.

In the project directory, just run:

```
$ ./initpost.sh -c "New post title"
```

## Tags page

All tags are gathered in a single page where visitors can find the blog posts separate by its tags.

![Tags Page Screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566430436/tags-page-screenshot_eeyyt8.jpg)

Check it out [here](https://jekflix.rossener.com/tags/).

## About page

An About page is provided by default, you can delete it at any moment.

![About Page Screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566430703/about-page-screenshot_rgchze.jpg)

Check it out [here](https://jekflix.rossener.com/about/).

## Contact page

A contact form created with Vue is present in the template, so you don't have to do it from scratch.

![Contact Page Screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566476192/contact-page-screenshot_efux2y.jpg)

Check it out [here](https://jekflix.rossener.com/contact/).

## 404 error page

The template also handles 404 errors already.

![404 Page Screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566476323/404-page-screenshot_qiieyi.jpg)

Check it out [here](https://jekflix.rossener.com/404/).

## Feed RSS

A feed file is automatically generated on every build.

Check it out a sample [here](https://jekflix.rossener.com/feed.xml).

## Disqus

Jekflix Template implements the Disqus plugin, allowing visitors to comment in posts.

All you have to do is provide a `disqus_username` in the `site.yml` file (add link here).

## Featured post (optional)

In this 2.0 version, a hero lockup got added to the home page, like Netflix does with movies.

To turn on/off this feature, change the value `show_hero` to `true/false` in the `site.yml` (add link here).

Example with hero:

```yaml
# site.yml
show_hero: true
```

![Page with hero screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566477681/page-with-hero-screenshot_ixyjzp.jpg)

Example without hero:

```yaml
# site.yml
show_hero: false
```

![Page without hero screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566477862/page-without-hero-screenshot_gobnva.jpg)

## Home page pagination (optional)

There are two different options to show the posts in the home page, the first one is loading new posts when scrolling down and the second one is adding pagination.

To add pagination, you need to set how many posts should appear per page in the `site.yml` file using the property `paginate` and passing an integer number.

Example:

```yaml
# site.yml
paginate: 12
```

## Posts sidebar (optional)

As many people has asked for, Jekflix Template 2.0 adds an optional sidebar to posts. To show/hide the sidebar, change the property `two_columns_layout` in the `posts.yml` file (add link here).

Example with two columns:

```yaml
# posts.yml
two_columns_layout: true
```

![Post with two columns screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566476793/two-columns-screenshot_phumrl.jpg)

Example with one column:

```yaml
# posts.yml
two_columns_layout: false
```

![Post with one column screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566476792/one-column-screenshot_m1k0xt.jpg)

## Paginated posts (optional)

You can also boost your advertising views by paginating posts. To do that, set the property `paginate` to `true` in your post file and use the divider `--page-break--` where you want to break it into new pages.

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

It would look like this:

![Paginated Page Screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566430021/paginated-page-screenshot_zx4xjn.jpg)

## "Before you go" modal (optional)

To keep visitors interested in your content, you can show them some posts recommendations before they leave the page.

In the `posts.yml` file (add link here), set the `show_modal_on_exit` property to `true`:

Example:

```yaml
# posts.yml
show_modal_on_exit: true
```

You can also add it when the visitor reaches the post end:

```yaml
# posts.yml
show_modal_on_finish_post: true
```

The modal looks like:

![Modal screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566478245/before-you-go-screenshot_prrplk.jpg)

## Post recommendation

By default, all posts show a post recommendation when visitor reaches the end of the article, like:

![Recommendation Screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566478555/recommendation-screenshot_wzhchs.jpg)

This feature is supposed to be similar to the Netflix recommendation when you finish a movie or serie episode.

## SEO optmized

All posts have meta tags and descriptions, besides JSON-LD, which is recommended by Google and can boost your position on search engines.

Also, all posts are ready to be shared on social media, which means they will have their respective images and titles added to the sharing snippet.

## Netlify CMS ready

The newest addition to the Jekflix Template 2.0 is the Netlify CMS integration.

If you deploy your blog into [Netlify](https://www.netlify.com) and go through [some steps](https://www.netlifycms.org/docs/add-to-your-site/#enable-identity-and-git-gateway), you will be able to create/edit posts using an editor, access a workflow panel and change every aspect of your blog with some clicks.

To access the Netlify CMS, just go to `yourdomain.com/admin`.

Here are some screenshots:

![Netlify CMS post list screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566479287/netlify-page-1_a0qezm.jpg)

![Netlify CMS post edition screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566479287/netlify-page-2_aupygb.jpg)

![Netlify CMS workflow screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566479287/netlify-page-3_bj5sks.jpg)

![Netlify CMS site settings screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566479287/netlify-page-4_ycfqdp.jpg)

![Netlify CMS theme settings screenshot](https://res.cloudinary.com/dm7h7e8xj/image/upload/v1566479287/netlify-page-5_k6dan9.jpg)
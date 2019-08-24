# Environment

Before starting, make sure you have [Ruby](https://www.ruby-lang.org/en/documentation/installation/) and [NodeJS](https://nodejs.org/) installed.

Then install Jekyll:

```
$ gem install jekyll
```

# Installing template

1. Fork the [Jekflix Template](https://github.com/thiagorossener/jekflix-template/fork)
2. Clone the repo you just forked:
```
$ git clone https://github.com/<your-github-username>/jekflix-template.git
```
3. Access the local project:
```
$ cd path/to/jekyll-template
```
4. Install npm packages:
```
$ npm install
```
5. Build Jekyll:
```
$ bundle exec jekyll build
```
6. Then run Gulp:
```
$ gulp
```

# Running local

After the steps above, to run Jekyll locally, you'll just need to run Gulp:
```
$ gulp
```

# Customization

*Jekflix Template* allows you to personalize your site with several settings. See the [docs](https://github.com/thiagorossener/jekflix-template/wiki/settings) for more details.

For advanced theme customization, check the directory `src/styl` for Stylus files.

---

Is that documentation missing something? Isn't it clear enough? Help me improve it by filing a [Github issue](https://github.com/thiagorossener/jekflix-template/issues/new).
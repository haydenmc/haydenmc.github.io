# [hayden.fyi](https://hayden.fyi)

This is my website. 😊

## Notes To Self

`bundle install` to install dependencies.

`bundle update` to update dependencies.

`bundle update --bundler` to update the bundler version.

`bundle exec jekyll serve` to build + start server.

### Ruby version

Ruby is pinned to 4.0 in `.ruby-version` and `Dockerfile` (keep them in sync). Jekyll depends on `eventmachine`, whose latest release (1.2.7) uses C APIs removed in Ruby 4.1. Move to 4.1+ once a compatible `eventmachine` is released.

### Docker

`docker build -t jekyll-site .`

`docker run --rm -p 4000:4000 -v .:/site:Z jekyll-site`
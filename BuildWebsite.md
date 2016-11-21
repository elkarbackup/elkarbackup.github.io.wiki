Check your Ruby version
```sh
# Ruby required, min version 2.2
ruby --version
```
<!--
Create a file Gemfile
```
source 'https://rubygems.org'
gem 'github-pages', group: :jekyll_plugins
```
-->
Install dependencies and run server
```sh
# Install required packages
bundle install

# Run jekyll server
bundle exec jekyll serve

```
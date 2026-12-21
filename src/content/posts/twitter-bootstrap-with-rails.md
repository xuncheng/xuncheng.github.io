---
title: "Twitter Bootstrap with Rails"
pubDatetime: 2013-07-14T00:00:00+08:00
description: "Set up Twitter Bootstrap in a Rails app via bootstrap-sass, complete with ERB and Haml application layouts and flash message partials."
tags:
  - "Rails"
  - "Bootstrap"
  - "CSS"
  - "Tech"
---

### 1. Install the Bootstrap-Sass Gem

Sass is a default for CSS development in Rails so I recommend installing Thomas McDonald’s [bootstrap-sass](https://github.com/thomas-mcdonald/bootstrap-sass) gem.

add `bootstrap-sass` in the **Gemfile**

``` ruby
gem 'bootstrap-sass'
```

and run `$ bundle install`

### 2. Include the Twitter Bootstrap Javascript
Include the twitter bootstrap javascript files by modifying the file **app/assets/javascripts/application.js**

``` js
//= require jquery
//= require jquery_ujs
//= require bootstrap
//= require_tree .
```

### 3. Import the Twitter Bootstrap CSS
Add a new file **app/assets/stylesheets/bootstrap_and_overrides.css.scss**

``` css
@import "bootstrap";
```

### 4. Default Application Layout with Twitter Bootstrap
Twitter Bootstrap provides additional elements for a more complex page layout.

Replace the contents of the file **app/views/layouts/application.html.erb** with this:

ERB version: [https://gist.github.com/xuncheng/5998747](https://gist.github.com/xuncheng/5998747)

```erb file=application.html.erb
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><%= content_for?(:title) ? yield(:title) : "Rails Bootstrap" %></title>
    <meta name="description" content="<%= content_for?(:description) ? yield(:description) : "Rails Bootstrap" %>">
    <%= stylesheet_link_tag "application", :media => "all" %>
    <%= javascript_include_tag "application" %>
    <%= csrf_meta_tags %>
  </head>
  <body>
    <header class="navbar navbar-fixed-top">
      <nav class="navbar-inner">
        <div class="container">
          <%= render 'layouts/navigation' %>
        </div>
      </nav>
    </header>
    <main role="main">
      <div class="container">
        <div class="content">
           <div class="row">
            <div class="span12">
              <%= render 'layouts/messages' %>
              <%= yield %>
            </div>
          </div>
          <footer>
          </footer>
        </div>
      </div>
    </main>
  </body>
</html>
```

HAML version: [https://gist.github.com/xuncheng/5998755](https://gist.github.com/xuncheng/5998755)

```haml file=application.html.haml
!!!
%html
  %head
    %meta{:content => "width=device-width, initial-scale=1.0", :name => "viewport"}
      %title= content_for?(:title) ? yield(:title) : "Rails Bootstrap"
      %meta{:content => content_for?(:description) ? yield(:description) : "Rails Bootstrap", :name => "description"}
        = stylesheet_link_tag "application", :media => "all"
        = javascript_include_tag "application"
        = csrf_meta_tags
  %body
    %header.navbar.navbar-fixed-top
      %nav.navbar-inner
        .container
          = render 'layouts/navigation'
    %main{:role => "main"}
      .container
        .content
          .row
            .span12
              = render 'layouts/messages'
              = yield
          %footer
```

### 5. Flash Messages with Twitter Bootstrap
For CSS styling with twitter bootstrap, create a partial for flash messages in **app/views/layouts/_messages.html.erb** like this:

ERB version: [https://gist.github.com/xuncheng/5998767](https://gist.github.com/xuncheng/5998767)

```erb file=_flash_messages.html.erb
<% flash.each do |name, msg| %>
  <% if msg.is_a?(String) %>
    <div class="alert alert-<%= name == :notice ? "success" : "error" %>">
      <a class="close" data-dismiss="alert">&#215;</a>
      <%= content_tag :div, msg, :id => "flash_#{name}" %>
    </div>
  <% end %>
<% end %>
```

HAML version: [https://gist.github.com/xuncheng/5998779](https://gist.github.com/xuncheng/5998779)

```haml file=_flash_messages.html.haml
- flash.each do |name, msg|
  - if msg.is_a?(String)
    %div{:class => "alert alert-#{name == :notice ? "success" : "error"}"}
      %a.close{"data-dismiss" => "alert"} ×
      = content_tag :div, msg, :id => "flash_#{name}"
```

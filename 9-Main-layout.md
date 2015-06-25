Before get to work with views(visual part of the app), let's update the main __layout__ file.

First of all rename it from application.html.erb to application.haml

__application/views/layouts/application.haml__
```html
!!!
%html
  %head
    %title BookShelf
    = stylesheet_link_tag    'application', media: 'all', 'data-turbolinks-track' => true
    = javascript_include_tag 'application', 'data-turbolinks-track' => true
    = csrf_meta_tags
  %body
    .container
      %nav.navbar.navbar-default
        .container-fluid
          .navbar-header
            %a.navbar-brand{:href => "/"} Rails bookshelf
      = yield
```

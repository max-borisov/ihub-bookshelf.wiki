Lets view data we created so far.

If course we can connect to the database and view databases, tables and rows. But there is anothe way how to fetch and manipulate with data as simple ruby objects using __rails console__ command.

Open terminal and type the following:
```console
rails console
```

Now you are able to run commands:

![Rails console](https://github.com/max-borisov/ihub-bookshelf/blob/master/md/rails-console.png)

Get list of users:

```console
ap User.all
```

Here is what you get:

![Get users in rails console](https://github.com/max-borisov/ihub-bookshelf/blob/master/md/rails-console-users.png)

__ap__ - is a shortcut for the __awesome_print gem__ which shows objects in more friendly way.

Now you can view/create/delete/update active record models and so on.

Play around with these commands:

Find user with id 1
```ruby
ap User.find(1)
```

Get all books
```ruby
ap Book.all
```

Get first book from the list
```ruby
ap Book.first
```

Get last review
```ruby
ap Review.last
```

Get first book title
```ruby
ap Book.first[:title]
```

Check is a last user admin
```ruby
ap User.last.admin?
```

Destroy all orders
```ruby
ap Order.destroy_all
```

Destroy first book
```ruby
ap Book.first.destroy
```

Get amount of users
```ruby
ap User.count
```

***

### Helpfull links

* [Rails console](http://guides.rubyonrails.org/command_line.html#rails-console)
* [Rails Console Shortcuts, Tips, and Tricks](https://pragmaticstudio.com/blog/2014/3/11/console-shortcuts-tips-tricks)
* [Active Record Query Interface](http://guides.rubyonrails.org/active_record_querying.html)
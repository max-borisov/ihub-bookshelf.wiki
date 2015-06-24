It's time to create the first web page - books catalog.

Open terminal and type the following:

```console
rails generate controller books index new create show edit update destroy
```

Where __books__ - controller name and other - controller actions.

A __books_controller.rb__ file will created under __app/controllers__ directory.

__app/controllers/books_controller.rb__

```ruby
class BooksController < ApplicationController
  def index
  end

  def new
  end

  def create
  end

  def show
  end

  def edit
  end

  def update
  end

  def destroy
  end
end
```

Lets update __index action__ to get all books ordered by creation date.

```ruby
def index
  @books = Book.order(created_at: :asc).all
end
```

View files also will be generated.

![Books views](https://github.com/max-borisov/ihub-bookshelf/blob/master/md/views-books.png)

Update __app/views/books/index.html.haml__ file

```ruby
= render 'shared/flash_notice' if notice
.pull-left
.pull-right.book-count-block
  %p.text-info
    = pluralize(@books.count, 'book')
    in the catalog
.clearfix
= render @books
```

Create __app/views/books/_book.html.haml__ file
```ruby
- book_url = book_path(book)
.row
  .col-md-2.book-cover
    = link_to book_cover(h(book.title), book.amazon_id), book_url, title: h(book.title)
  .col-md-8.book-info-block
    %h2= link_to h(book.title), book_url, title: h(book.title)
    %h5
      by #{h(book.author)}
    %p
      %span ISBN-10:
      = book.isbn
    %p
      %span Published:
      = format_pub_date(book.pub_date)
    %p
      = sanitize(book.description.truncate_words(50), tags: %w(p h5 ul li)) + ' ' + link_to('more', book_url)
      \.
  .col-md-2.book-price-block
    %p.price-box.text-center= number_to_currency(book.price)
    = render 'add_to_cart', book: book
%hr/
```





Update routes file !!!!


***

### Helpful links

* rails server
* SCSS
* controller, views
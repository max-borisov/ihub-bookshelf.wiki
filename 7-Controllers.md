We have models and database filled in with data, so it's time to generate controllers which are glue between models and views.

```console
rails generate controller books index new create show edit update destroy
```

Where __books__ - controller name and other - controller actions.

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

```console
rails generate controller users show destroy
```

__app/controllers/users_controller.rb__

```ruby
class UsersController < ApplicationController
  def show
  end

  def destroy
  end
end
```

```console
rails generate controller reviews create destroy
```

__app/controllers/reviews_controller.rb__

```ruby
class ReviewsController < ApplicationController
  def create
  end

  def destroy
  end
end
```

```console
rails generate controller shopping_cart_items index create destroy
```

__app/controllers/shopping_cart_items_controller.rb__

```ruby
class ShoppingCartItemsController < ApplicationController
  def index
  end

  def create
  end

  def destroy
  end
end
```

```console
rails generate controller orders index create
```

__app/controllers/orders_controller.rb__

```ruby
class OrdersController < ApplicationController
  def index
  end

  def create
  end
end
```


For each controller rails created views, assets files and helpers.

__app/views__ folder:

![Views directory](https://github.com/max-borisov/ihub-bookshelf/blob/master/md/views-folder.png)

__app/assets__ folder:

![Views directory](https://github.com/max-borisov/ihub-bookshelf/blob/master/md/assets-folder.png)

__app/helpers__ folder:

![Views directory](https://github.com/max-borisov/ihub-bookshelf/blob/master/md/helpers-folder.png)

***

### Helpful links

* [Action Controller Overview](http://guides.rubyonrails.org/action_controller_overview.html)
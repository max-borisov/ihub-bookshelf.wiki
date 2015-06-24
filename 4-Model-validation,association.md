This is how your **models** folder should look like:

![Models folder](https://github.com/max-borisov/ihub-bookshelf/blob/master/md/models-folder.png)

We are going to update models by specifying **associations** with other models and **validation** rules.

#### book.rb

```ruby
class Book < ActiveRecord::Base
  has_many :reviews, dependent: :destroy

  validates :title, :author, :pub_date, :price, :isbn, :description, presence: true
  validates :title, :author, length: { maximum: 150 }
  validates :isbn, length: { maximum: 12 }, format: { with: /[\d\-]+/ }
  validates :amazon_id, length: { maximum: 50 }, format: { with: /[\dA-Z]+/ }
  validates :isbn, :amazon_id, uniqueness: { message: 'is not unique' }
  validates :price, numericality: true
end
```

#### review.rb

```ruby
class Review < ActiveRecord::Base
  belongs_to :user
  belongs_to :book
end
```

#### user.rb

```ruby
class User < ActiveRecord::Base
  has_many :reviews, dependent: :destroy
  has_many :shopping_cart_items, dependent: :destroy
  has_many :books, through: :shopping_cart_items
  has_many :orders, dependent: :destroy

  validates :name, presence: true
end
```

#### shopping_cart_item.rb

```ruby
class ShoppingCartItem < ActiveRecord::Base
  belongs_to :user
  belongs_to :book
end
```

#### order.rb

```ruby
class Order < ActiveRecord::Base
  belongs_to :user
  has_many :order_items, dependent: :destroy

  validates :user_id, :total_price, presence: true
end
```

#### order_item.rb

```ruby
class OrderItem < ActiveRecord::Base
  belongs_to :order
  belongs_to :book
end
```

***

### Helpfull links

* [Active Record Associations](http://guides.rubyonrails.org/association_basics.html)
* [Active Record Validations](http://guides.rubyonrails.org/active_record_validations.html)
There will be 6 models:

* **user** - manage user accounts
* **book** - manage books
* **review** - manage reviews
* **shopping_cart_item** - manage user shopping cart
* **order** - manage orders
* **order_item** - manage order items

Lets generate models using **rails generate** command:

```console
rails generate model book title:string author:string description:text price:'decimal{10,2}' pub_date:date amazon_id:string:uniq isbn:string:uniq
```

A new migration file file will be generated under **db/migrate** directory.

It will look like this:

```ruby
class CreateBooks < ActiveRecord::Migration
  def change
    create_table :books do |t|
      t.string :title
      t.string :author
      t.text :description
      t.decimal :price, precision: 10, scale: 2
      t.date :pub_date
      t.string :amazon_id
      t.string :isbn

      t.timestamps null: false
    end
    add_index :books, :amazon_id, unique: true
    add_index :books, :isbn, unique: true
  end
end
```

```console
rails generate model review text:text user:references book:references
```

```console
rails generate model user name:string email:string:uniq admin:boolean
```

Open **xxxxx_creare_users_.rb** file under **db/migrate** folder and set default value for admin column:

```ruby
class CreateUsers < ActiveRecord::Migration
  def change
    create_table :users do |t|
      t.string :name
      t.string :email
      t.boolean :admin, default: false

      t.timestamps null: false
    end
    add_index :users, :email, unique: true
  end
end
```

```console
rails generate model shopping_cart_item user:references book:references
```

```console
rails generate model order user:references total_price:'decimal{10,2}'
```

```console
rails generate model order_item order:references book:references
```

Example of migrations folder:

![Migrations folder](https://github.com/max-borisov/ihub-bookshelf/blob/master/md/migrations-folder.png)

It's time to apply migrations:

```
rake db:migrate
```

This command will create the database and models. Also **db/schema.rb** file is available now.

By the way, the following will return the list of all available **rake commands**:

```console
rake -T
```

***

### Helpfull links

* [Active Record Basics](http://guides.rubyonrails.org/active_record_basics.html)
* [Active Record Migrations](http://guides.rubyonrails.org/active_record_migrations.html)
* [Active Record Associations](http://guides.rubyonrails.org/association_basics.html)
* [The Rails Command Line](http://guides.rubyonrails.org/command_line.html)
Migrations are a convenient way for you to alter your database in a structured and organized manner. You could edit fragments of SQL by hand but you would then be responsible for telling other developers that they need to go and run them. You’d also have to keep track of which changes need to be run against the production machines next time you deploy.

Active Record tracks which migrations have already been run so all you have to do is update your source and run rake db:migrate. Active Record will work out which migrations should be run. It will also update your db/schema.rb file to match the structure of your database.

A migration is a subclass of ActiveRecord::Migration that implements two methods: up (perform the required transformations) and down (revert them).

* add_column
* add_index
* change_column
* change_table
* create_table
* drop_table
* remove_column
* remove_index
* rename_column

**Example**

```.rb
class CreateProducts < ActiveRecord::Migration
  def up
    create_table :products do |t|
      t.string :name
      t.text :description
 
      t.timestamps
    end
  end
 
  def down
    drop_table :products
  end
end
```


## Rails Migrations to Add a Column ##

```
rails g migration AddUserIdToPosts
```

Update the migration file, so the $ rake db:migrate command will add the user_id column to the posts table.

```.rb
class AddUserIdToPosts < ActiveRecord::Migration
  def change
    add_column :posts, :user_id, :integer
  end
end
```

## Remove column ##

```
rails g migration RemoveTitleFromArticle 'title:string'
```
rails auto create migration file 

```.rb
class RemoveTitleFromArticle < ActiveRecord::Migration[5.2]
  def change
    remove_column :articles, :title, :string
  end
end
```
$ rake db:migrate

## Add index ##

```.rb
class AddCodeToProduct < ActiveRecord::Migration
  def change
    add_index :product, :code
  end
end
```

After running rake db:migrate both a column and an index will be added to product table.

```.rb
class AddNumberToUser < ActiveRecord::Migration
  def change
    add_index :user, [:number1, :number2]
  end
end
```

## How to add foreign key to associated model instance? ##

When you already have users and uploads tables and wish to add a new relationship between them.

All you need to do is: just generate a migration using the following command:

```
rails g migration AddUserToUploads user:references
```

Which will create a migration file as:

```
class AddUserToUploads < ActiveRecord::Migration
  def change
    add_reference :uploads, :user, index: true
  end
end
```

Then, run the migration using rake db:migrate. This migration will take care of adding a new column named user_id to uploads table (referencing id column in users table), PLUS it will also add an index on the new column.



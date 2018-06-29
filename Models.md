## rails g model ##
### Basic Command ###
This command generates a model named product with 2 fields, name, which is a string, and quantity, which is an integer. By not specifying the type for name, rails defaults to using string. Below is a complete list of types that you can use with the modal generator. 

``` 
rails g model Product name quantity:integer
```

### Field type list ###
* integer
* primary_key
* decimal
* float
* boolean
* binary
* string
* text
* date
* time
* datetime
* timestamp

You can also specify the size of a field as seen below.
```
rails g model Client name:string{100}
```

## Active Record Associations ##

### The belong_to Association ###

A belongs_to association sets up a one-to-one connection with another model, such that each instance of the declaring model "belongs to" one instance of the other model. 

For example, if your application includes authors and books, and each book can be assigned to exactly one author, you'd declare the book model this way:

![belong_to relationship](http://guides.rubyonrails.org/images/belongs_to.png)

**Note:** belongs_to associations must use the singular term. If you used the pluralized form in the above example for the author association in the Book model, you would be told that there was an "uninitialized constant Book::Authors". This is because Rails automatically infers the class name from the association name. If the association name is wrongly pluralized, then the inferred class will be wrongly pluralized too.

The corresponding migration might look like this:
```.rb
class CreateBooks < ActiveRecord::Migration[5.0]
  def change
    create_table :authors do |t|
      t.string :name
      t.timestamps
    end
 
    create_table :books do |t|
      t.belongs_to :author, index: true
      t.datetime :published_at
      t.timestamps
    end
  end
end
```

### The has_many Association ###

A has_many association indicates a one-to-many connection with another model. You'll often find this association on the "other side" of a belongs_to association. This association indicates that each instance of the model has zero or more instances of another model. For example, in an application containing authors and books, the author model could be declared like this:

![has_many relationship](http://guides.rubyonrails.org/images/has_many.png)

**Note:** The name of the other model is pluralized when declaring a has_many association.

The corresponding migration might look like this:

```.rb
class CreateAuthors < ActiveRecord::Migration[5.0]
  def change
    create_table :authors do |t|
      t.string :name
      t.timestamps
    end
 
    create_table :books do |t|
      t.belongs_to :author, index: true
      t.datetime :published_at
      t.timestamps
    end
  end
end
```
### m:n Association ###

many-to-many connection with another model. 

For example, consider a medical practice where patients make appointments to see physicians. The relevant association declarations could look like this:

![m:n relationship](http://guides.rubyonrails.org/images/has_many_through.png)

The corresponding migration might look like this:

```.rb
class CreateAppointments < ActiveRecord::Migration[5.0]
  def change
    create_table :physicians do |t|
      t.string :name
      t.timestamps
    end
 
    create_table :patients do |t|
      t.string :name
      t.timestamps
    end
 
    create_table :appointments do |t|
      t.belongs_to :physician, index: true
      t.belongs_to :patient, index: true
      t.datetime :appointment_date
      t.timestamps
    end
  end
end
```

## What is the difference between new and build? ##

For an ActiveRecord Association new and build are the same.

By the way it is rails source code (5.1). new is the alias

```.rb
Def  Build ( Attributes  =  {},  Ando Block ) 
  Attoassociation . Build ( Attributes ,  Ando Block ) 
End 
Alias_method  : new ,  : Build
```

Let’s take a look at a simple user/organization relationship to see how new and build work for assocations.

First we create, the following migration:
```.rb
class UserOrganizationTables < ActiveRecord::Migration
  def change
    create_table :users, force: :cascade do |t|
      t.string   :email, null: false
      t.string   :crypted_password
      t.string   :salt
      t.string   :first_name
      t.string   :last_name
      t.timestamps
    end

    create_table :organizations, force: :cascade do |t|
      t.string   :name, null: false
      t.timestamps
    end

    create_table :user_organizations, force: :cascade do |t|
      t.belongs_to :user
      t.belongs_to :organization
      t.timestamps
    end
  end
end
```

With the following relations:

```.rb
class Organization < ActiveRecord::Base
  has_many :user_organizations
  has_many :users, through: :user_organizations
end

class UserOrganization < ActiveRecord::Base
  belongs_to :user
  belongs_to :organization
end

class User < ActiveRecord::Base
  has_many :user_organizations
  has_many :organizations, through: :user_organizations
end
```

Now to create a user within this organization, we can use the users relation an organization object:

```.rb
def create
  @organization = Organization.find(params[:organization_id])
  @user = @organization.users.new(user_params)
end

def user_params
  params.require(:user).permit(:email, :password, :password_confirmation))
end
```

## Find vs Where ##

find => This return single record if the given primary_key(id) exists in the system otherwise in will give an error.

```
Model.find(required_id_value)
```

find_by => This will return single record depends on the given attribute, and if the value of the attribute is not exist in the DB it will return nil.

```
Model.find_by_name("your name")
```

where => This will return **an active record relation** with zero or more records you need to use first to return only one record or nil in case zero records return.

```
Model.where(id: id_value).first
```

## How to use Scope ##

Scope adds a class method for retrieving and querying objects.

```.rb
class Shirt < ActiveRecord::Base
  scope :red_shirts, -> { where(color: red) }
end
```
Now this allows you to access red shirts by simply doing this:

```.rb
Shirt.red_shirts.each do 
  #do_something
end
```

## How to use find_by, instead of where ##

```
result = Article.where(description: "Description").first
```

equivalent to 

```
result = Article.find_by_description("Description")
```



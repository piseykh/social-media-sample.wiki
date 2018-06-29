## rails g controller ##

```
rails g scaffold_controller Testing
```
By execute a command above to create Testing Controller, automatically following files below created but there is no routes configured.

```
create    app/controllers/testings_controller.rb
create    app/views/testings
create    app/views/testings/index.html.erb
create    app/views/testings/edit.html.erb
create    app/views/testings/show.html.erb
create    app/views/testings/new.html.erb
create    app/views/testings/_form.html.erb
create    test/controllers/testings_controller_test.rb
create    test/system/testings_test.rb
create    app/helpers/testings_helper.rb
create    app/views/testings/index.json.jbuilder
create    app/views/testings/show.json.jbuilder
create    app/views/testings/_testing.json.jbuilder
```

## How to pass variables from Controller to View ##

app/ controllers/novel_controller.rb
```.rb
class NovelController < ApplicationController
      def index
        @title = 'Shattered View: A Novel on Rails'
      end
end
```
app/views/novel/index.html.erb

```
<h1><%= @title %></h1>
```

## Why we need to use strong_parameters? ##

This is a better security practice to help prevent accidentally allowing users to update sensitive model attributes. It provides an interface for protecting attributes from end-user assignment. This makes Action Controller parameters forbidden to be used in Active Model mass assignment until they have been whitelisted.

```.rb
class PeopleController < ActionController::Base
    def create
        Person.create(person_params)
    end

    private
    def person_params
        params.require(:person).permit(:name, :age)
    end
end
```

Using "Person.create(params[:person])" would raise an ActiveModel::ForbiddenAttributesError exception because it'd be using mass assignment without an explicit permit step.

Using a private method to encapsulate the permissible parameters is a good pattern since you'll be able to reuse the same permit list between create and update.

## Local variable vs Instance variable ##

### Local variable ###
Local variables begin with a lowercase letter or _. The scope of a local variable ranges from class, module, def, or do to the corresponding end or from a block's opening brace to its close brace {}.

### Instance variable ###

```.rb
class Customer
   def initialize(id, name, addr)
      @cust_id = id
      @cust_name = name
      @cust_addr = addr
   end
   def display_details()
      puts "Customer id #@cust_id"
      puts "Customer name #@cust_name"
      puts "Customer address #@cust_addr"
   end
end

# Create Objects
cust1 = Customer.new("1", "John", "Wisdom Apartments, Ludhiya")
cust2 = Customer.new("2", "Poul", "New Empire road, Khandala")

# Call Methods
cust1.display_details()
cust2.display_details()
```

Here, @cust_id, @cust_name and @cust_addr are instance variables.

An instance variable, on the other hand, is visible anywhere else in the instance of the class in which it has been defined (this is different from a class variable, which is shared between all instances of a class). Keep in mind, though, that when you define the instance variable is important. If you define an instance variable in one method, but try to use it in another method before calling the first one, your instance variable will have a value of nil. 
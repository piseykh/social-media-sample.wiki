## What is DRY ##
DRY (Don’t Repeat Yourself) is a principle of Software Development to reducing repetition of information or codes.

## Make this controller DRY ##
```book_controller.rb
class BookController < ApplicationController

    def index
        @books = Book.all
    end
  
    def show
        @book = find_book_by_id
    end
  
    def new
        @book = Book.new
    end
  
    def create
        book = Book.new(params[:book].permit(:title, :author))
        book.save
        redirect_to root_path
    end
  
    def edit
        @book = find_book_by_id
    end
  
    def update
        book = find_book_by_id
        book.update(params[:book].permit(:title, :author))
        redirect_to root_path
    end
  
    def destroy
        book = find_book_by_id
        book.destroy
        redirect_to root_path
    end

    def find_book_by_id
        Book.find(params[:id])
    end
  end
```

## What is helper and partial? ##

### Partial ###
Partial templates also called partials for short which allow us to create reusable HTML fragments into not repeat ourselves as much as possible.

_form.html.erp is our partial template.

```_form.html.erb
<%= form_with(model: article, local: true) do |form| %>

  <div class="field">
    <%= form.label :title %>
    <%= form.text_field :title %>
  </div>

  <div class="field">
    <%= form.label :description %>
    <%= form.text_area :description %>
  </div>

  <div class="actions">
    <%= form.submit %>
  </div>
<% end %>

```
We're going to render partial template in edit.html.erb and new.html.erb
edit.html.erb 

```edit.html.erb
<h1>Editing Article</h1>
<%= render 'form', article: @article %>
```

new.html.erb

```new.html.erb
<h1>New Article</h1>
<%= render 'form', article: @article %>
```

articles_controller.rb is our controller and it will pass article object to our its template.
```article_controller.rb
class ArticlesController < ApplicationController
  def edit
    @article = Article.find(params[:id])
  end

  def new
    @article = Article.new
  end
end
```

### Helpers ### 

Rails provides to make common tasks in our view template easier. We can add our own custom helpers. 

The helpers are methods defined inside Ruby modules. Whenever we generate a controller, Rails is going to generate a Helper file to match but when we create our own helper please make sure that the file name and the helpers module name match. Helper methods are available in view template. Helpers are Ruby file so that means we can write Ruby code in them.

Helper useful for:
* Frequently used code
* Storing complex code to simplify view templates

Example define helper method in applicaion_helper.rb 

```application_helper.rb
module ApplicationHelper
    def other_method
      my_method
    end
end
```
Then in your view you can call it easily:
```
<%= my_method %>
```







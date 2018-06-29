## Q1. Explain these words below. ##

### resources ###

Resource routing allows you to quickly declare all of the common routes for a given resourceful controller. Instead of declaring separate routes for your index, show, new, edit, create, update and destroy actions, a resourceful route declares them in a single line of code.

Just include resources :articles in routes.rb rails auto generate following routes for us. 

```
articles     GET    /articles             articles#index
             POST   /articles             articles#create
new_article  GET    /articles/new         articles#new
edit_article GET    /articles/:id/edit    articles#edit
article      GET    /articles/:id         articles#show
             PATCH  /articles/:id         articles#update
             PUT    /articles/:id         articles#update
             DELETE /articles/:id         articles#destroy

```

### member vs collection ###

A member route will require an ID, because it acts on a member. A collection route doesn't because it acts on a collection of objects.

```rb
resources :photos do
  member do
    get :preview
  end
end
```
```rb
resources :photos do
  collection do
    get :search
  end
end
```

Preview is an example of a member route, because it acts on (and displays) a single object. Search is an example of a collection route, because it acts on (and displays) a collection of objects.

### namespace ###

This is the simple option. When you use namespace, it will prefix the URL path for the specified resources, and try to locate the controller under a module named in the same manner as the namespace.

```rb
namespace :admin do
  resources :users
end
```

```
Prefix Verb   URI Pattern                Controller#Action
admin_users GET    /admin/users(.:format)     admin/users#index
            POST   /admin/users(.:format)     admin/users#create
admin_user  GET    /admin/users/:id(.:format) admin/users#show
            PATCH  /admin/users/:id(.:format) admin/users#update
            PUT    /admin/users/:id(.:format) admin/users#update
            DELETE /admin/users/:id(.:format) admin/users#destroy
```

As you can see, admin was added as a prefix in the URI path (/admin/users) and as a module containing the controller (admin/users#index). With this code, Rails will expect Admin::UsersController to be located at app/controllers/admin/users_controller.rb.

## Q4. Define routes of these uri below. ##

new company page
  - /admin/companies/:id/new (GET)

- create company page
  - /admin/companies (POST)

- edit company infos
  - /admin/companies/:id (PUT)

- delete a company
  - /admin/companies/:id (DELETE)

routes.rb

```rb
Rails.application.routes.draw do
namespace :admin do
    resources :companies
  end
end
```


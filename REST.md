## Q1. http methods ##

```
resources :users
```


|URL   |action   | HTTP method  | role |
|---|---|---|---|
| /users  | index  | GET  |  display all users |
|/users/new|new|GET| render create user form and capture input data and pass to create action
||create|POST|save user data to database|
|/users/:id/edit|edit|GET|render edit form page and capture update data and pass to update action |
|/users/:id|show|GET|display a particular detail|
|/users/:id|update|PATCH/PUT|update user data to database|
|/users/:id|destroy|DELETE|destroy a particular user|


## Q2. What is CRUD which is basic functions of life cycle of data? And describe http method of C,R,U,D ##

### http method of C,R,U,D ###
* Create => POST 
* Read   => GET   
* Update => PUT 
* Delete => DELETE

PUT is used for updating an existing resource\
POST is used for creating a new resource

**Create**
```rb
def create
    @article = Article.new(article_params)
end
```

**Read**

```rb
def new
    @article = Article.new
end
```

**Update**
```rb
def update
    article = Article.find(params[:id])
    article.update(params[:article].permit(:title, :description))
    redirect_to root_path
end
```

**Delete**
```rb
def destroy
    article = Article.find(params[:id])
    article.destroy
    redirect_to root_path
end
```




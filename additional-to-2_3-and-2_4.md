# Ruby Programming #
## 21. Create a function which takes an array. Return true if any of the elements is duplicated and return false if not ##

```rb
def check (arr)
    0.upto(arr.length-1) do |i|
        (i+1).upto(arr.length-1) do |j|
            if arr[i] == arr [j]
                return true
            end
        end
    end
    return false
end
result = is_duplicated([5,2,1,1])
```

## 22. Create a function which take an array. Return an array of duplicate elements in ascending order ##

```rb
def check(arr)
    new_arr=[]
    arr.each do |i|
        if not new_arr.include? i
            new_arr.push(i)
        end
    end
    0.upto(new_arr.length-1) do |i|
        (i+1).upto(new_arr.length-1) do |j|
            if new_arr[i] > new_arr[j]
                a =  new_arr[i];
                new_arr[i] = new_arr[j];
                new_arr[j] = a; 
            end
        end
    end
    return new_arr
end
arr = [1,2,3,1,0,5,2,0]
result = check(arr)
```

## 23. Create a function which takes an array. Return a hash tht has "duplicate elements" as its keys and "the number of times they appear" as its values ##

```rb
def check(arr)
    hash = {}
    temp = []
    0.upto(arr.length-1) do |i|
        if not temp.include? arr[i]
            (i+1).upto(arr.length-1) do |j|
                if arr[i] == arr[j]
                    temp.push(arr[i])
                    if not hash.key?(arr[i])
                        hash.store(arr[i],2)
                    else 
                        hash[arr[i]] = hash[arr[i]] +1
                    end
                end
            end
        end
    end
    return hash
end
arr = [1,1,1,2,3,4,1,2,3,4]
result = check(arr)
```

# REST #
## Q3. URI architectures/ Write uri of blog application that user post article and other user can add comment ##

**models**

```rb
class User < ApplicationRecord
  has_many :articles
end
```

```rb
class Article < ApplicationRecord
  belongs_to :user
  has_many :comments
end
```

```rb
class Comment < ApplicationRecord
  belongs_to :article
end
```

### URI architectures ###

**show user's details**
/users/:id [GET]

**show an user's articles**
/users/:id/articles [GET]

**new article**
/articles/new [GET]\
/articles     [POST]

**show comments of an article**
/articles/:id/comments [GET]

**user add comments to article**
/articles/:id/ [GET]\
/articles/:id/ [POST]


## Q4. Write urls and functions of these functions below. ##
routes.rb

```rb
Rails.application.routes.draw do
  resources :articles do
    resources :comments
    resources :users
  end
end
```

**1) comments [GET]**


URL: /articles/:article_id/comments [GET]\
Controller#Action: comments#index

```rb
def index
  @comments = Comment.where(article_id:params[:id])
end
```

**2) Create a new article【GET]**

URL: /articles/new [GET], Controller#Action: articles#create\


```rb
def new
  @article = Article.new
end
```

**3) Creating a new article【POST]**

URL: /articles  [POST], Controller#Action: articles#create

```rb
def create
  @article = Article.new(article_params)
  @article.save
end
```

**4) User's detail page 【GET]**

URL: /articles/:article_id/users [GET]  Controller#ACTION: users#index

```rb
def index
  article = Article.find(params[:id])
  @user = User.find(article.user_id)
end
```

**5) Detele an article【DELETE]**

URL: /articles/:id [DELETE] Controller#ACTION: articles#destroy

```rb
def destroy
  @article = Article.find(params[:id])
  @article.destroy
end
```

# Routing #

## Q2. Define routes of Company detail, Project index, Project detail ##

**routes.rb**
```rb
resources :projects do
    member do
      get :companies
    end
end
```

**Project Index**

URL: /projects  [GET]  Controller#Action: projects#index

**Project Details**

URL: /projects/:id  [GET]  Controller#Action: projects#show

**Company Details**

URL: /projects/:id/companies  [GET]  Controller#Action: projects#companies

## Q3. Define routes of company ranking page and get a project's likes count. ##

URL: /companies/ranking  [GET] , Controller#Action: companies#ranking 

```rb
def ranking
  companies = Company.all
  ranking={}
  companies.each do |company|
    company_likes=0
    company.projects.each do |project|
      likes = project.project_likes.count()
      company_likes += likes
    ranking[company.name]=company_likes
    end
  end  
  @ranking=ranking.sort_by {|k,v| v}.reverse
end
```

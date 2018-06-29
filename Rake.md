Rake is Ruby Make, a standalone Ruby utility that replaces the Unix utility 'make', and uses a 'Rakefile' and .rake files to build up a list of tasks. In Rails, Rake is used for common administration tasks

```
rake db:migrate 
```

Runs the migrations which haven't been run yet.

```
rake db:rollback
```

will get you back one step

```
rake db:rollback STEP=n
```

Will roll you back n migrations where n is the number of recent migrations you want to rollback. 


```
rake routes
```

Rails routing configurations are kept in config/routes.rb file.

Taking parameters depends on many things. rake routes will show with routes take parameters. Member actions will take parameters. 

```
posts     GET        /posts(.:format)          posts#index
          POST       /posts(.:format)          posts#create
edit_post GET        /posts/:id/edit(.:format) posts#edit
```

In the last line, you will url like posts/:id/edit. This path requires :id parameter. You can call this route many ways. One of them is like:

```
edit_post_path(@post)
```

## DSL, General-purpose programming language #

### General-purpose programming language ###

Programming languages in common use designed to solve a wide range of problems. They include procedural, functional and object-oriented programming languages, including scripting and/or dynamically typed languages. Examples of general-purpose programming languages include Ruby, Python Java ...

### DSL ###

A domain-specific language is a specialized computer language designed for a specific task. This is a contrast to general-purpose languages

Creating a DSL similar to the ones above is a similar matter to creating any language. You need to figure out your languages semantics (what it means) and syntax (how it looks). Then you need to implement a parser for translating the syntax to something a computer can understand and an interpreter to actually use it.

## What happen when you execute these commands below? ##

### DB ###

```
rake db:migrate
```
runs migrations for the current env that have not run yet

```
rake db:create
```
Creates the database from DATABASE_URL or config/database.yml for the current RAILS_ENV (use db:create:all to create all ...

```
rake db:migrate:reset
```
runs db:drop db:create db:migrate

```
rake db:drop
```
drops the database for the current env

### Other ###

```
rake -T
```
Get a List of All Rake Tasks

## Make rake task named 'finc' and execute from terminal ##

create a rake file => lib/tasks/finc.rake

```rb
desc 'Display FINC'
task :finc do
  0.upto(4) do
    puts "FINC"
  end
end
```
Then you be able to execute rake finc in terminal




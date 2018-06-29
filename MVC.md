## Why we need MVC? ##
* Separate user interface from business logic.
* Instant pages, get your admin page up and running faster, few options and click few button and all admin pages are done. It enables us to spend more time focus on developing application rather than have to develop administration screens. 
* Better HTML control
* Simpler debugging, instead of complicated web form life cycle your code either go to routes, controller or view, no page life cycle 
* With adaptive rendering, MVC allow the same user interface to render on different devices.

## What is Model ##

The model represents the data and does nothing else. The model does NOT depend on the controller or the view. Model objects are the parts of the application that implement the logic for the application's data domain. Often, model objects retrieve and store model state in a database. For example, a Product object might retrieve information from a database, operate on it, and then write updated information back to a Products table in SQL Server database.

## What is View? ##

The view displays the model data and sends user actions (e.g. button clicks) to the controller. The view can be independent of both the model and the controller or be the controller, and therefore depend on the model.

## What is Controller ##

The controller provides model data to the view and interprets user actions such as button clicks. The controller depends on the view and the model. In some cases, the controller and the view are the same object.

## How these MVC related each other? ##

* Request made at browser
* Controller either renders a view template or communicates with model
* Model communicates with database
* Model sends back information to controller
* Controller renders view

![untitled diagram](https://user-images.githubusercontent.com/28955400/41505233-547556d2-722e-11e8-9abc-b29a0c6f36d6.jpg)

## What is the advantage of MVC ##

**Faster development process:** MVC supports rapid and parallel development. With MVC, one programmer can work on the view while other can work on the controller to create business logic of the web application. The application developed using MVC can be three times faster than application developed using other development patterns.
Ability to provide multiple views: In the MVC Model, you can create multiple views for a model. Code duplication is very limited in MVC because it separates data and business logic from the display.

**Support for asynchronous technique:** MVC also supports asynchronous technique, which helps developers to develop an application that loads very fast.

**Modification does not affect the entire model:** Modification does not affect the entire model because model part does not depend on the views part. Therefore, any changes in the Model will not affect the entire architecture.

**MVC model returns the data without formatting:** MVC pattern returns data without applying any formatting so the same components can be used and called for use with any interface.

## Rewrite the codes below by following MVC architecture ##

## Why we should not write LOGIC on View? ##

All business logic should be in the MODEL. 
* Controller - bridge between the model and view. Decides where to go next.
* View - displays the data, gathers user input
* Model - business logic, interface to data store.

Because if you need to change business logic, you should not need to modify view.
For example, the view should receive its data and no need to know anything about where it comes from. 





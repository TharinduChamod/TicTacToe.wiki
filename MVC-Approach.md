# MVC Approach
I build Tic Tac Toe game using java MVC architecture. 

***

## In this application,

* Model – Store data about variables, get signals from controller and check for winner
* View – View contains all GUIs of game that show to user. It is showing details based on model and changes that happens in controller
* Controller – Here controller is doing event handling of model and build interface between model and view


### VIEW
View has GUI of the program. So, also it has its methods to change the view base on model data. Instance of view is created in Main method for execution. Instance of Model is in View.
 
These methods used to get and set view based on Model’s data.

GUI : -
To get view, Main Class should be executed.
 

### MODEL
Model Contains variables that view is depended. It has its own getter and setter methods to set data on view and get data changes from controller. Rather than that it checks the winner of game by method.
It has instance of View (Create using Model’s Constructor).
 
Variables Used for View instance and Constructor
 


### CONTROLLER

Controller do the main job for program. It checks changes on view that were done by users and send those changes to Model. For this program controller doing event handling of application.
It has both View and Model instances in it (Created Through Constructor). And variables used in Model and View. 
 

### MAIN
Main Class contains instance of view. It executes program and do the job with support of View, Model and Controller.
 


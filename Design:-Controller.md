#Controller Design

##Overview of Responsibilities
The controller will manage the connection between the view and the model. It will coordinate all input from the view with the model's business logic and signal the creation of views. The controller file will be imported at the top of every loaded view and will populate the current view's data object based on the POST parameters passed to it. The POST parameters will include the command name with arguments passed after the command name in order to direct the controller to the proper functionality.

##Diagrams

##Explanation
###Classes and Members
####Controller Class:
\+ handleInput()
This function generates a data object based on the set POST variables that will be consumed by the view it's generating via it's private generateView() function.

\- generateView()
This function will generate a view based on the page loaded. 

###General Usage Example

###Handling Errors
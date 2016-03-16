#Controller Design

##Overview of Responsibilities
The controller will manage the connection between the view and the model. It will coordinate all input from the view with the model's business logic and signal the creation of views. The controller file will be imported at the top of every loaded view and will populate the current view's data object based on the POST parameters passed to it. The POST parameters will include the command name with arguments passed after the command name in order to direct the controller to the proper functionality.

##Diagrams
###Page Booting

##Explanation
###Classes and Scripts:
####The Page Booter (engine/pagebooter.php)
The page booter will be included in every page.

####Controller Class:
grabData(): To keep the controller agnostic to the layout of the view, all communication from the controller to the view is done via a grabData() function. The grabData() function is where the controller will handle POST and GET vars - making the necessary calls to the model to process the inputs.

###General Usage Example

###Handling Errors
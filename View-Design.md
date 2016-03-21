# View

### Overview

The view will accept input before being sent to the controller and print out the data received from the controller. 

### UML for View

![UML for view](http://i.imgur.com/hSNlrkE.jpg)

**viewData:** This data object is set up by instantiating the controller class and grabbing the data associated with the current view.

**printView():** Takes in the viewData object and print out all of the data associated with it. This will be accomplished through PHP functions that check to see if specific sets of data are present and, if they are, printing them out within a common layout.

### Errors

Either the model or the controller should verify that the data passed back to the view is valid, but if there is nothing associated with the viewData object at all then a 404 page will be displayed alerting users that what they were requesting does not exist. The 404 page should only be called if a user attempts to directly navigate via URL to a specific page.
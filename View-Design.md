# View

## Overview

The view will accept input before being sent to the controller and print out the data received from the controller. It will also include a JavaScript library that can interface with AJAX at runtime. All input it receives from the controller will be defined in a globally accessible and predetermined $data object -- which will be set by the controller before the view is required in by the PHP script.

## Errors

Either the model or the controller should verify that the data passed back to the view is valid, but if there is nothing associated with the viewData object at all then a 404 page will be displayed alerting users that what they were requesting does not exist. The 404 page should only be called if a user attempts to directly navigate via URL to a specific page.
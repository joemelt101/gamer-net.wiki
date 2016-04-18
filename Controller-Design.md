#Overview of Responsibilities
The controller will manage the connection between the view and the model. It will coordinate all input from the view with the model's business logic and signal the creation of views. A view specific controller file will be imported at the top of every loaded view and will populate the current view's data object based on the POST parameters passed to it. The POST parameters will be the way that arguments can be passed to the controller.
The controller will take one of two forms. The first of which will be the page specific controller. This controller will be for initializing the page. The second of which will be AJAX. The AJAX side of the controller will handle dynamic requests and transfer data to and fro using JSON.
The primary benefit of using a controller is to allow the view to be edited without needing to edit the controller with it - assuming the data it consumes and the events it fires remain the same. In other words, it decouples the view from the business logic.

#Classes and Scripts:
##.htaccess File 
This file redirects the users to the page.php in order for the proper view to be loaded.
```
#prevents users from being able to see active directory
#Options -Indexes
Options FollowSymLinks
#custom 404 page
RewriteEngine On
#leave this commented
#RewriteBase /
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
#RewriteRule ^homer/gamer-net/(.*)$ http://cyberdyn3.centralus.cloudapp.azure.com/homer/gamer-net/page.php?page=$1 [NC,L]
#golden
RewriteRule ^(.*)$ page.php?page=$1 [NC,L]
#RewriteRule ^gamer-net/(.*)$ gamer-net/page.php?page=$1 [NC,L]
```
##Script for Page.php:  
This script handles what the .htaccess presents to it. Basically, it receives the redirect from .htaccess which includes the page to be loaded and loads the view from the view/views folder. In addition, it imports the model for use by the controller and imports the controller class – creating it and calling it’s getData() function.
```
<?php
    require_once('controller/php_libs/helper.php');
	
	$data = new stdClass()
	
	if (!empty($_GET['page']))
    {
        $page = $_GET['page'];
        $contentUrl = "view/views/" . $page . "_page.php";
        if (!file_exists($contentUrl))
            $contentUrl = "view/views/404.html";
        else
        {
            require_once("controller/controllers/" . $page . "_controller.php");
            $controller = new Controller();
			$data = $controller->getData();
        }
        require_once($contentUrl);
    }
?>
```
##Controller Class
**getData()**:  
To keep the controller agnostic to the layout of the view, all communication from the controller to the view is done via a getData() function. The getData() function is where the controller will handle POST and GET variables - making the necessary calls to the model to process the inputs. Finally, it outputs the view specific data in its return statement.
Handling Errors
Errors will be handled by the controller class when the getData() function is called on it. It could decide to load a different view or it could pass in different data to the current view telling it to display an error - all depending on what is required by the logic at hand. 
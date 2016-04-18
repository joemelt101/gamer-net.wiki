## Design by: 
Kean Mattingly

***

## Integration Testing

***

The following shall be performed and examined to make sure that the intended reactions result.

To make sure the database tables exist and are working properly:
* Use the "SHOW TABLES LIKE 'tablename';" which should return more than 0
* Check that all variables within each table exist
 * SELECT * FROM 'tablename'

After confirming that the tables exist, ensure that the controller is able to properly access them:
* Fill in database with dummy data
* Write down what each function within the controller should return given a set of specific inputs
* Run the controller with the given inputs and check the output against what the prior calculated output
* Run tests multiple times with various sets of data to ensure that nothing unintended is changed in the process of pulling data from the database

Confirm that the view interacts correctly with the model
* Landing Page
 * "Find users near you..." should be populated with data gotten from the controller's getUsers(location) function. Testing again involves dummy data used to verify that correct outputs are displayed
 * "Most played" should be populated with data gotten from the controller's getGames(amount, sortBy) function. Testing again involves dummy data used to verify that correct outputs are displayed
 * Login should only exist if the user is not logged in.
 * If the user is not logged in the login button should take the user to the login page.
 * If the user is logged in, the login button should be replaced with a profile/logout button.
 * The "Sign up" button should only exist if a user is not logged in.
 * The "Sign up" button should take the user to the sign up page.
 * If the user is logged in, the "Sign up" button should be removed.
 * Everything else is static
* Login
 * A username text field should exist which allows a user to input a username.
 * A password text field should exist which allows a user to input a password that is hidden behind asterisks.
 * A login button should exist which should upon being clicked call a login(username, password) function which checks if the username and password combo match an existing combo in the database
 * If the login is incorrect, an error message should be displayed and the user should be redirected to the login page again.
 * If the login is incorrect, the user should only have access to guest features of the site
 * If the login is successful, the user should be taken to the landing page
* User Page
 * The user page should only be accessible to a user that is currently logged in
 * The "Friends", "Games", "Location", "About me", "Profile Picture" and "Social media links" modules should be populated with data from the controller's getUserDetails(username) function.
 * The "Comments" module should be populated with data from the controller's getUserComments(username, commentType) function
 * The logout button should log the user out and redirect the user to the landing page when clicked
* Messages
 * The "Messages" page should only be accessible to those users that are logged in
 * A list of conversations should be populated with data from the controller's getUserConversations(username) function
 * When a conversation is clicked, the user should be presented with a list of messages populated with data from the controller's getUserMessages(username, username) function
 * When a conversation is clicked, the user be presented with a profile picture for each member of the conversation, gotten from the controller's getUserPicture(username) function
 * The logout button should log the user out and redirect the user to the landing page when clicked

## Regression Testing

***

After the system has been updated, the tests listed above will be run through again to ensure that the new additions did not break or alter any of the old code.

## User Acceptance Testing

***

* A group of five or more individuals unfamiliar with the site or the workings thereof will be asked to navigate the site and do specific tasks such as:
 * Sign up
 * Login
 * Edit their profile
 * Make a friend request
 * Contact a friend
 * Post a message
 * Add a game to their library

## Unit Testing

***

* Use dummy data for the controller and model to operate on. Write out output before running tests and compare to make sure that the data output by the methods within the controller and model are the same as those that should be returned
* Check what will happen if users have more than the max amount of friends
* Check what will happen if users have written to much in a message/post
* Check what will happen if users have set the location to be large or small
* Check what will happen if users have more than the max amount of games

## Verification

***

* Functional
 * About me - yes
 * Add friends - yes
 * Add location - yes
 * Add/remove games - yes
 * Create Profile - yes
 * Delete Profile - yes
 * Login and logout securely - yes
 * Remove Friends - yes
 * Search for other users that play the same game - yes
 * Search other users based on location - yes
 * Search other users based on username - yes
 * Specify game consoles with favorite game list - yes
 * Star/favorite/want to play a game - yes
 * Upload profile picture - yes
 * Link social media - yes
 * Send private messages - yes
 * Users have "current status" - yes
 * Game suggestions - no
 * Reputation - no
* Non-functional
 * Easily navigated GUI - TBD
 * Scalable - TBD
 * Handles high volume of users with a 1 second response time - TBD
 * Extensible - TBD
 * Easy enough to use without tutorial - TBD
 * HTTPS encryption - yes
 * No required input after buttons - TBD
 * Passwords secured with hashing/salt - yes

## Validation

***

 * TBD

## Edge Cases

***

* A user inputs a zero character username
* A user inputs a username with too many (defined as more than twenty) characters
* A user inputs a password with too many (defined as more than twenty) characters
* A user does not input a password
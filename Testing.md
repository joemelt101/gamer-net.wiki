## Integration Testing

***

To make sure the database tables exist and are working properly:
* Use the "SHOW TABLES LIKE 'tablename';" which should return more than 0
* Check that all variables within each table exist
 * SELECT * FROM 'tablename'

After confirming that the tables exist, ensure that the controller is able to properly access them:
* Fill in database with dummy data
* Write down what each function within the controller should return given a set of specific inputs
* Run the controller with the given inputs and check the output against what the prior calculated output

Confirm that the view interacts correctly with the model
* Landing Page
 * Check if the "Users near you..." loaded correctly
 * Check if the "Most played" loaded correctly
 * Everything else is static
* 
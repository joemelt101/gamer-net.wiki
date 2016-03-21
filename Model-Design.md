# Model
## Overview
The model will be responsible for storing and distributing all the big data of the system. It will accept commands from the controller to execute mysql statements and return the data in a json format (if select statement). The controller will not give direct sql statements to the model to execute, the model is not just the database, but also the logic for performing database functions (select, insert, delete, etc.). The model will consist of multiple php classes, each responsible for handling database logic of a specific table. (See ERD wiki page for details on database architecture).

##Design
The model php classes will be using Laravel 5.2's Eloquent. Laravel is a free, open-source PHP framework that helps with development of model-view-controller websites. Eloquent ORM (object-relational-mapping) is used for interaction with the database and allows us to perform database queries in a way that feels like object oriented programming.

Model Class With Eloquent Example

    <?php
    namespace App;
    use Illuminate\Foundation\Auth\User as Authenticatable;

    class User extends Authenticatable
    {
        protected $table = 'user';
        protected $primaryKey = 'user_id';
        public $timestamps = false;

        protected $fillable = [
          'name', 'email', 'password',
        ];

        protected $hidden = [
          'password', 'remember_token',
        ];
    }

Note that in the above example I specified a custom table called 'user', by default, eloquent uses the table that is the model's name (in lowercase) in plural form, so if I did not specify the table, eloquent would assume the name of the table in our database is 'users', but in our database we did not use plural form for any of the tables. We may change this for simplicity.

Eloquent also assumes that tables have a primary auto incrementing key called 'id'. Our database has an auto incrementing key for the user, but it is named 'user_id', which is why the above code sets the $primaryKey variable. In addition to the assumption of the primary key, eloquent assumes 'created_at' and 'updated_at' columns to exist in our database tables. This is a nice feature, and we will probably take advantage of it, but currently the database does not have these columns which is why the $timestamps variable exists and is set to false.

Probably the most important part of the model is the actual connection to the database. Usually to connect to a database with php you have to do something like this:

    <?php
        $servername = "localhost";
        $username = "username";
        $password = "password";

        // Create connection
        $conn = new mysqli($servername, $username, $password);

        // Check connection
        if ($conn->connect_error) {
            die("Connection failed: " . $conn->connect_error);
        } 
        echo "Connected successfully";
    ?>

But thanks to laravel, there is a .env file located on the server that stores all the database credentials, so we never have to worry about manually connecting to the database which is nice because we won't have to omit certain parts of our php code to keep our credentials safe. Also, the .env file is already part of .gitignore, so it won't be included in the github repository.

It is important to note that for the most part, eloquent handles A LOT when it comes to database tables, so most of our models will look something like this:

    <?php
        namespace App;
        use Illuminate\Database\Eloquent\Model;

        class Game extends Model
        {
        }

From the controller, if I wanted to create a new game and set the name to 'Halo', I would do something like this:

    $game = new Game;
    $game->name = 'halo';
    $game->save();

The 'name' is an attribute of the column 'game', and I was able to set it as if it was an object. It really is that simple.
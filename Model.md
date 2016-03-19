# Model
## Overview
The model will be responsible for storing and distributing all the big data of the system. It will accept commands from the controller to execute mysql statements and return the data in a json format (if select statement). The controller will not give actual sql statements to the model to execute, the model is not just the database, but also the logic for performing database functions (select, insert, delete, etc.). The model will consist of multiple php classes, each responsible for handling database logic of a specific table. (See ERD wiki page for details on database architecture).

##Design
The model php classes will be using Laravel 5.2's Eloquent. Laravel is a free, open-source PHP framework that helps with development of model-view-controller websites. Eloquent ORM (object-relational-mapping) is used for interaction with the database and allows us to perform database queries in a way that feels like object oriented programming.

PHP Class Example

    <?php
      namespace App;
      use Illuminate\Foundation\Auth\User as Authenticatable;

      class User extends Authenticatable
      {
        protected $fillable = [
          'name', 'email', 'password',
        ];

        protected $hidden = [
          'password', 'remember_token',
        ];
      }
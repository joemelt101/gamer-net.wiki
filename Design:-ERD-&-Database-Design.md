# ERD & Database Design
## ERD 
[Imgur link  to ERD](http://i.imgur.com/9nEevL7.png)

^ switch above to actual image, rather than link
## Tables

* User
     1. user_id (PK)
     2. username
     3. salt
     4. hash_pass
     5. gender
     6. age
     7. availabilty
     8. is_admin
    
      **The User table will hold all data related to the user. After account creation a user is assigned a unique id and allocated space in our database.**

* Friend
     1. user_id (PK/FK)
     2. friend_id 
     3. accepted
     4. blocked

     **The Friend table will hold all of our users friend requests. After a user requests to be friends with another user a row in the table is created for that particular request. The accept flag of the "send-ee" is always set, once the receiver has accept the request his flag is also set. Or system will check which requests both have flags set and display your friends..**


* Game
     1. developer
     2. year
     3. name
     4. game_id (PK)
     5. genre
     6. type
     7. platform

     **The Game table will hold all data related to games the user plays. After account creation a user is asked which games he owns/plays. That list is saved into our database for later queries, such as searching for friends based on games played or genre. The master list of games will be user created, the team can't be held responsible for updating the master games list.**


* Location
     1. user_id (FK)
     2. location_id (PK)
     3. city
     4. state
     5. zip_code

     **The Location table will hold user location data. When an account is created a user will be prompted to enter various location data. This will be later queried to find users based on location, such as users that live in Columbia, MO.**

## phpMyAdmin 
phpMyAdmin is a free software tool written in PHP, intended to handle the administration of MySQL over the Web. phpMyAdmin supports a wide range of operations on MySQL and MariaDB. Frequently used operations (managing databases, tables, columns, relations, indexes, users, permissions, etc) can be performed via the user interface, while you still have the ability to directly execute any SQL statement.




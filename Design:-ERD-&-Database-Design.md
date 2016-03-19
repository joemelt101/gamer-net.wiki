# ERD & Database Design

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

< The User table will hold all data related to the user. After account creation a user is assigned a unique id and allocated space in our database.>

* Friend
     1. user_id (PK/FK)
     2. friend_id 
     3. accepted
     4. blocked

* Game
     1. developer
     2. year
     3. name
     4. game_id (PK)
     5. genre
     6. type
     7. platform
* Location
     1. user_id (FK)
     2. location_id (PK)
     3. city
     4. state
     5. zip_code

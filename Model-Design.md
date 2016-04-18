# Model
## Overview
The model will be responsible for storing and distributing all the big data of the system. It will accept commands from the controller to execute mysql statements and return the data in a json format (if select statement). The controller will not give direct sql statements to the model to execute, the model is not just the database, but also the logic for performing database functions (select, insert, delete, etc.). The model will consist of multiple php classes, each responsible for handling database logic of a specific table. (See ERD wiki page for details on database architecture).

##JavaScript AJAX Library Interface    
    int getCurrentUserID()
    string getCurrentUserAlias()
    bool setCurrentUserAlias(string alias)
    string getCurrentUserUserName(int userID)
    bool setCurrentUserUsername(string newUsername)
    string getCurrentUserStatus(int userID)
    bool setCurrentUserStatus(string newStatus)
    string getCurrentUserEmail()
    bool setCurrentUserEmail(string newEmail)
    Location getCurrentUserLocation()
    bool setCurrentUserLocation(string city, string state, string zip)
    Friend[] getCurrentUserFriends()
    Game[] getCurrentUserGames()
    bool addGame(Game newGame)
    bool removeGame(Game gameToRemove)
    bool blockUser(int userID)
    bool unblockUser(int userID)
    bool acceptFriendRequest(int acceptedID)
    bool declineOrDeleteFriendRequest(int toDecline)
    
    Custom Objects Formats Defined Below 
    Game: {string gameID, string developer, string platform, string genre, string type}
    Location: {string city, string state, string zipcode}
    Friend: {int id, string alias, string username, string status, string availability, string email, Location location, Game[] games}
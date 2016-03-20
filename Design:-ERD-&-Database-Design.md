# ERD & Database Design
## ERD 
[Imgur link  to ERD](http://i.imgur.com/9nEevL7.png)
## SQL
`    -- phpMyAdmin SQL Dump

-- version 4.0.10deb1

-- http://www.phpmyadmin.net

--

-- Host: localhost

-- Generation Time: Mar 20, 2016 at 12:07 AM

-- Server version: 5.5.47-0ubuntu0.14.04.1

-- PHP Version: 5.5.9-1ubuntu4.14

​

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";

SET time_zone = "+00:00";

​

​

/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;

/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;

/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;

/*!40101 SET NAMES utf8 */;

​

--

-- Database: `gamer-net`

--

​

-- --------------------------------------------------------

​

--

-- Table structure for table `contactInfo`

--

​

CREATE TABLE IF NOT EXISTS `contactInfo` (

  `user_id` bigint(8) unsigned NOT NULL,

  `platform` varchar(25) NOT NULL,

  `username` varchar(40) NOT NULL,

  PRIMARY KEY (`user_id`)

) ENGINE=InnoDB DEFAULT CHARSET=latin1;

​

-- --------------------------------------------------------

​

--

-- Table structure for table `friend`

--

​

CREATE TABLE IF NOT EXISTS `friend` (

  `user_id` bigint(8) unsigned NOT NULL,

  `friend_id` bigint(8) unsigned NOT NULL,

  `accepted` tinyint(1) NOT NULL DEFAULT '0',

  `blocked` tinyint(1) NOT NULL DEFAULT '0',

  KEY `user_id` (`user_id`,`friend_id`),

  KEY `friend_id` (`friend_id`)

) ENGINE=InnoDB DEFAULT CHARSET=latin1;

​

--

-- Dumping data for table `friend`

--

​

INSERT INTO `friend` (`user_id`, `friend_id`, `accepted`, `blocked`) VALUES

(1, 2, 1, 0),

(2, 1, 1, 0);

​

-- --------------------------------------------------------

​

--

-- Table structure for table `game`

--

​

CREATE TABLE IF NOT EXISTS `game` (

  `developer` varchar(50) NOT NULL,

  `year` smallint(4) unsigned DEFAULT NULL,

  `name` varchar(40) NOT NULL,

  `game_id` bigint(8) unsigned NOT NULL AUTO_INCREMENT,

  `genre` varchar(20) NOT NULL,

  `type` tinyint(1) NOT NULL DEFAULT '0',

  `platform` varchar(30) NOT NULL,

  PRIMARY KEY (`game_id`),

  UNIQUE KEY `game_id` (`game_id`)

) ENGINE=InnoDB  DEFAULT CHARSET=latin1 AUTO_INCREMENT=3 ;

​

--

-- Dumping data for table `game`

--

​

INSERT INTO `game` (`developer`, `year`, `name`, `game_id`, `genre`, `type`, `platform`) VALUES

('bungie', 2001, 'Halo: Combat Evolved', 1, 'FPS', 0, 'Xbox'),

('Valve & Hidden Path', 2012, 'CS: GO', 2, 'FPS', 0, 'PC');

​

-- --------------------------------------------------------

​

--

-- Table structure for table `location`

--

​

CREATE TABLE IF NOT EXISTS `location` (

  `user_id` bigint(8) unsigned NOT NULL,

  `location_id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,

  `city` varchar(30) NOT NULL,

  `state` varchar(20) NOT NULL,

  `zip_code` smallint(5) unsigned NOT NULL,

  PRIMARY KEY (`location_id`),

  KEY `user_id` (`user_id`)

) ENGINE=InnoDB DEFAULT CHARSET=latin1 AUTO_INCREMENT=1 ;

​

--

-- Dumping data for table `location`

--

​

INSERT INTO `location` (`user_id`, `location_id`, `city`, `state`, `zip_code`) VALUES

(1, 0, 'Dallas', 'Texas', 65535);

​

-- --------------------------------------------------------

​

--

-- Table structure for table `user`

--

​

CREATE TABLE IF NOT EXISTS `user` (

  `user_id` bigint(8) unsigned NOT NULL AUTO_INCREMENT,

  `username` varchar(25) NOT NULL,

  `salt` int(16) NOT NULL,

  `hash_pass` varchar(64) NOT NULL,

  `gender` tinyint(1) NOT NULL,

  `age` tinyint(3) unsigned NOT NULL DEFAULT '18',

  `availability` tinyint(1) NOT NULL DEFAULT '0',

  `is_admin` tinyint(1) NOT NULL DEFAULT '0',

  PRIMARY KEY (`user_id`),

  UNIQUE KEY `username` (`username`),

  UNIQUE KEY `user_id` (`user_id`)

) ENGINE=InnoDB  DEFAULT CHARSET=latin1 AUTO_INCREMENT=3 ;

​

--

-- Dumping data for table `user`

--

​

INSERT INTO `user` (`user_id`, `username`, `salt`, `hash_pass`, `gender`, `age`, `availability`, `is_admin`) VALUES

(1, 'user1', 11111111, 'sf45kjskdjf4k', 1, 18, 1, 1),

(2, 'user2', 11111111, 'sdkfj4k3jl4kj3', 1, 18, 0, 0);

​

-- --------------------------------------------------------

​

--

-- Table structure for table `user_games`

--

​

CREATE TABLE IF NOT EXISTS `user_games` (

  `user_id` bigint(8) unsigned NOT NULL,

  `game_id` bigint(8) unsigned NOT NULL,

  KEY `user_id` (`user_id`),

  KEY `game_id` (`game_id`)

) ENGINE=InnoDB DEFAULT CHARSET=latin1;

​

--

-- Dumping data for table `user_games`

--

​

INSERT INTO `user_games` (`user_id`, `game_id`) VALUES

(1, 1),

(2, 2);

​

--

-- Constraints for dumped tables

--

​

--

-- Constraints for table `contactInfo`

--

ALTER TABLE `contactInfo`

  ADD CONSTRAINT `contactInfo_ibfk_1` FOREIGN KEY (`user_id`) REFERENCES `user` (`user_id`) ON DELETE CASCADE ON UPDATE NO ACTION;

​

--

-- Constraints for table `friend`

--

ALTER TABLE `friend`

  ADD CONSTRAINT `friend_ibfk_1` FOREIGN KEY (`user_id`) REFERENCES `user` (`user_id`) ON DELETE CASCADE ON UPDATE NO ACTION,

  ADD CONSTRAINT `friend_ibfk_2` FOREIGN KEY (`friend_id`) REFERENCES `user` (`user_id`) ON DELETE CASCADE ON UPDATE NO ACTION;

​

--

-- Constraints for table `location`

--

ALTER TABLE `location`

  ADD CONSTRAINT `location_ibfk_1` FOREIGN KEY (`user_id`) REFERENCES `user` (`user_id`) ON DELETE CASCADE ON UPDATE NO ACTION;

​

--

-- Constraints for table `user_games`

--

ALTER TABLE `user_games`

  ADD CONSTRAINT `user_games_ibfk_1` FOREIGN KEY (`user_id`) REFERENCES `user` (`user_id`) ON DELETE CASCADE ON UPDATE NO ACTION,

  ADD CONSTRAINT `user_games_ibfk_2` FOREIGN KEY (`game_id`) REFERENCES `game` (`game_id`) ON DELETE CASCADE ON UPDATE NO ACTION;

​

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;

/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;

/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;`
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




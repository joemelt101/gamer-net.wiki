# ERD & Database Design
## ERD 

![alt text](https://github.com/joemelt101/gamer-net/blob/premaster/documentation/gamer-net_ERD.PNG "Gamernet ERD")

## SQL
```

-- phpMyAdmin SQL Dump
-- version 4.0.10deb1
-- http://www.phpmyadmin.net
--
-- Host: localhost
-- Generation Time: Apr 15, 2016 at 02:53 AM
-- Server version: 5.5.47-0ubuntu0.14.04.1
-- PHP Version: 5.5.9-1ubuntu4.14

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8 */;

--
-- Database: `gamer-net`
--

-- --------------------------------------------------------

--
-- Table structure for table `contactInfo`
--

CREATE TABLE IF NOT EXISTS `contactInfo` (
  `user_id` bigint(8) unsigned NOT NULL,
  `platform` varchar(25) NOT NULL,
  `username` varchar(40) NOT NULL,
  PRIMARY KEY (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Table structure for table `game`
--

CREATE TABLE IF NOT EXISTS `game` (
  `game_id` bigint(8) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(40) NOT NULL,
  `developer` varchar(50) NOT NULL,
  `platform` varchar(30) NOT NULL,
  `genre` varchar(20) NOT NULL,
  `year` smallint(4) unsigned DEFAULT NULL,
  `type` tinyint(1) NOT NULL DEFAULT '0',
  PRIMARY KEY (`game_id`),
  UNIQUE KEY `game_id` (`game_id`)
) ENGINE=InnoDB  DEFAULT CHARSET=latin1 AUTO_INCREMENT=4 ;

--
-- Dumping data for table `game`
--

INSERT INTO `game` (`game_id`, `name`, `developer`, `platform`, `genre`, `year`, `type`) VALUES
(1, 'Halo: Combat Evolved', 'Bungie', 'Xbox', 'FPS', 2001, 0),
(2, 'CS: GO', 'Valve & Hidden Path', 'PC', 'FPS', 2012, 0),
(3, 'Half-Life', 'Valve', 'PC', 'FPS', 1998, 0);

-- --------------------------------------------------------

--
-- Table structure for table `location`
--

CREATE TABLE IF NOT EXISTS `location` (
  `user_id` bigint(8) unsigned NOT NULL,
  `city` varchar(30) NOT NULL,
  `state` varchar(20) NOT NULL,
  `zip_code` smallint(5) unsigned NOT NULL,
  PRIMARY KEY (`user_id`),
  UNIQUE KEY `user_id_2` (`user_id`),
  KEY `user_id` (`user_id`),
  KEY `user_id_3` (`user_id`),
  KEY `user_id_4` (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Table structure for table `relationship`
--

CREATE TABLE IF NOT EXISTS `relationship` (
  `user_id` bigint(8) unsigned NOT NULL,
  `friend_id` bigint(8) unsigned NOT NULL,
  `type` tinyint(1) NOT NULL DEFAULT '0',
  KEY `user_id` (`user_id`,`friend_id`),
  KEY `friend_id` (`friend_id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Dumping data for table `relationship`
--

INSERT INTO `relationship` (`user_id`, `friend_id`, `type`) VALUES
(5, 12, 2),
(12, 5, 2),
(5, 74, 0),
(74, 5, 1),
(5, 75, 1),
(75, 5, 0);

-- --------------------------------------------------------

--
-- Table structure for table `user`
--

CREATE TABLE IF NOT EXISTS `user` (
  `user_id` bigint(8) unsigned NOT NULL AUTO_INCREMENT,
  `username` varchar(20) NOT NULL,
  `email` varchar(64) NOT NULL,
  `alias` varchar(20) NOT NULL,
  `salt` int(16) NOT NULL,
  `hash_pass` varchar(64) NOT NULL,
  `gender` tinyint(1) NOT NULL DEFAULT '0',
  `age` tinyint(3) unsigned NOT NULL DEFAULT '18',
  `availability` tinyint(1) NOT NULL DEFAULT '0',
  `is_admin` tinyint(1) NOT NULL DEFAULT '0',
  PRIMARY KEY (`user_id`),
  UNIQUE KEY `user_id` (`user_id`),
  KEY `username` (`username`),
  KEY `username_2` (`username`)
) ENGINE=InnoDB  DEFAULT CHARSET=latin1 AUTO_INCREMENT=478 ;

--
-- Dumping data for table `user`
--

INSERT INTO `user` (`user_id`, `username`, `email`, `alias`, `salt`, `hash_pass`, `gender`, `age`, `availability`, `is_admin`) VALUES
(5, 'bob', 'bob@bob.com', 'bob', 697575092, 'c7ae571f952b2dc4e6ef3b9add86060b485d851a4112ab3766e0d43df71e2189', 0, 25, 0, 0),
(12, 'duffman2113', 'duffman2113@gmail.com', 'duffman2113', 1454365438, '4509bd924b39e2992bb6c1bc748c567c8873fe7fb5f0e33b1ab0462cd98a199e', 0, 21, 0, 0),
(74, 'blue', 'blue@blue.com', 'blue', 848131322, 'd898a4d41491084922f5f93306bd88cf4e3ef04616a67e8893eb26cc294f4df4', 0, 18, 0, 0),
(75, 'test498', 'test498@gmail.com', 'test498', 1497742147, '31a4cd4bdfc40b89bdc500fce668f5ee800450c944a3f60ff99c5828ab25d049', 0, 18, 0, 0);

-- --------------------------------------------------------

--
-- Table structure for table `user_games`
--

CREATE TABLE IF NOT EXISTS `user_games` (
  `user_id` bigint(8) unsigned NOT NULL,
  `game_id` bigint(8) unsigned NOT NULL,
  KEY `user_id` (`user_id`),
  KEY `game_id` (`game_id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Dumping data for table `user_games`
--

INSERT INTO `user_games` (`user_id`, `game_id`) VALUES
(5, 1),
(5, 2),
(5, 3);

--
-- Constraints for dumped tables
--

--
-- Constraints for table `contactInfo`
--
ALTER TABLE `contactInfo`
  ADD CONSTRAINT `contactInfo_ibfk_1` FOREIGN KEY (`user_id`) REFERENCES `user` (`user_id`) ON DELETE CASCADE ON UPDATE NO ACTION;

--
-- Constraints for table `location`
--
ALTER TABLE `location`
  ADD CONSTRAINT `location_ibfk_1` FOREIGN KEY (`user_id`) REFERENCES `user` (`user_id`) ON DELETE CASCADE ON UPDATE NO ACTION;

--
-- Constraints for table `relationship`
--
ALTER TABLE `relationship`
  ADD CONSTRAINT `relationship_ibfk_1` FOREIGN KEY (`user_id`) REFERENCES `user` (`user_id`) ON DELETE CASCADE ON UPDATE NO ACTION,
  ADD CONSTRAINT `relationship_ibfk_2` FOREIGN KEY (`friend_id`) REFERENCES `user` (`user_id`) ON DELETE CASCADE ON UPDATE NO ACTION;

--
-- Constraints for table `user_games`
--
ALTER TABLE `user_games`
  ADD CONSTRAINT `user_games_ibfk_1` FOREIGN KEY (`user_id`) REFERENCES `user` (`user_id`) ON DELETE CASCADE ON UPDATE NO ACTION,
  ADD CONSTRAINT `user_games_ibfk_2` FOREIGN KEY (`game_id`) REFERENCES `game` (`game_id`) ON DELETE CASCADE ON UPDATE NO ACTION;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;







```
## Tables

* User
     1. user_id (PK)
     2. username
     3. email
     4. alias
     5. salt
     6. hash_pass
     7. gender
     8. age
     9. availabilty
     10. is_admin
    
      **The User table will hold all data related to the user. After account creation a user is assigned a unique id and allocated space in our database.**

* Relationship
     1. user_id (PK/FK)
     2. friend_id 
     3. type

     **The relationship table will hold all the user's "friends" (because they won't be friends unless accepted or they could be blocked). When a user1 wants to be friends with user2, 2 rows in the relationship table are created. One row, the user_id will be user1 and friend_id will be user2. The other row is reverse. In the first row, type is set to 0, and in the second row, type is set to 1. 0 means requester and 1 means requestee. If user2 accepts user1's friend request, both rows are updated to have type 2, making them friends. The reason relationships are designed this way is to make it easy to get all of a specific user's relationships: SELECT * FROM relationship WHERE user_id=?;

type
0 = requester
1 = requestee
2 = currently friends
3 = blocker
4 = blockee

**


* Game
     1. game_id (PK)
     2. name
     3. developer
     4. platform
     5. genre
     6. year
     7. type

     **The Game table will hold all data related to games the user plays. After account creation a user is asked which games he owns/plays. That list is saved into our database for later queries, such as searching for friends based on games played or genre. The master list of games will be user created, the team can't be held responsible for updating the master games list.**


* Location
     1. user_id (FK/PK)
     3. city
     4. state
     5. zip_code

     **The Location table will hold user location data. When an account is created a user will be prompted to enter various location data. This will be later queried to find users based on location, such as users that live in Columbia, MO.**

## phpMyAdmin 
phpMyAdmin is a free software tool written in PHP, intended to handle the administration of MySQL over the Web. phpMyAdmin supports a wide range of operations on MySQL and MariaDB. Frequently used operations (managing databases, tables, columns, relations, indexes, users, permissions, etc) can be performed via the user interface, while you still have the ability to directly execute any SQL statement.




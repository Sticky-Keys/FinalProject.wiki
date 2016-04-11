## ERD
![](https://raw.githubusercontent.com/Sticky-Keys/FinalProject/master/facedin-erd.png)


## DDL
`
/* DDL for LinkedInSenior */
​
DROP TABLE IF EXISTS
  user_to_user_connection;
CREATE TABLE user_to_user_connection(
  user1_id bigint REFERENCES user(user_id) ON DELETE CASCADE,
  user2_id bigint REFERENCES user(user_id) ON DELETE CASCADE,
  PRIMARY KEY(user1_id, user2_id)
) ENGINE = INNODB;
​
CREATE TABLE IF NOT EXISTS user(
  user_id bigint PRIMARY KEY NOT NULL,
  username varchar(30) NOT NULL,
  name varchar(100),
  email varchar(100),
  date_of_birth date,
  phone_number varchar(15),
  permission boolean,/*this is for permission to edit a community; 1 means you can edit*/
  current_residency varchar(50) REFERENCES community(name) ON DELETE CASCADE,
  current_location varchar(75),
  past_employment varchar(5000),
  degrees varchar(5000),
  certificates varchar(5000),
  path varchar(100),
  marital_status boolean,/*1 = married*/
  edit_mode boolean, /* this is set when the user logs in. that way no other user can edit your stuff. */
  pword varchar(50) NOT NULL
) ENGINE = INNODB;
​
DROP TABLE IF EXISTS
  authentication;
CREATE TABLE authentication(
  hashed_pword char(40) NOT NULL,
  salt char(40) NOT NULL,
  uname varchar(30),
  id bigint PRIMARY KEY,
  FOREIGN KEY (id) REFERENCES user(user_id)
  ON DELETE CASCADE
) ENGINE = INNODB;
​
CREATE TABLE IF NOT EXISTS community(
  community_id bigint PRIMARY KEY NOT NULL,
  path varchar(100),
  name varchar(50),
  description varchar(10000),
  location varchar(500),
  rating int,/*5 is the best*/
  awards varchar(5000),
  interest_groups varchar(5000)
) ENGINE = INNODB;
​
DROP TABLE IF EXISTS
  feature_community;
CREATE TABLE feature_community(
  id bigint REFERENCES feature ON DELETE CASCADE,
  community_id bigint REFERENCES community ON DELETE CASCADE,
  PRIMARY KEY(id, community_id)
) ENGINE = INNODB;
​
DROP TABLE IF EXISTS
  feature_user;
CREATE TABLE feature_user(
  id bigint REFERENCES feature ON DELETE CASCADE,
  user_id bigint REFERENCES user ON DELETE CASCADE,
  PRIMARY KEY(id, user_id)
) ENGINE = INNODB;
​
DROP TABLE IF EXISTS
  messages;
CREATE TABLE messages(
  message_id bigint PRIMARY KEY,
  statement varchar(5000),
  email varchar(100) REFERENCES user(email) ON DELETE CASCADE,
  phone_number varchar(15) REFERENCES user(phone_number) ON DELETE CASCADE
) ENGINE = INNODB;
​
DROP TABLE IF EXISTS
  feature;
CREATE TABLE feature(
  id bigint NOT NULL PRIMARY KEY,
  name varchar(50)
) ENGINE = INNODB;
​
DROP TABLE IF EXISTS
  reviews;
CREATE TABLE reviews(
  id bigint PRIMARY KEY,
  name_ varchar(50),
  description varchar(10000), 
  guest boolean,/*1 is a guest, 0 is not*/
  rating int,
  FOREIGN KEY (id) REFERENCES community(community_id) ON DELETE CASCADE
) ENGINE = INNODB;
​
DROP TABLE IF EXISTS
  favorites;
CREATE TABLE favorites(
  id bigint PRIMARY KEY NOT NULL,
  community_name varchar(50),
  name_ varchar(50),
  notes varchar(5000),
  FOREIGN KEY (id) REFERENCES user(user_id) ON DELETE CASCADE
) ENGINE = INNODB;
​
DROP TABLE IF EXISTS
  interests;
CREATE TABLE interests(
  title varchar (50),
  interest_id bigint PRIMARY KEY NOT NULL
) ENGINE = INNODB;
​
DROP TABLE IF EXISTS
  community_interests;
CREATE TABLE community_interests(
  community_id bigint REFERENCES community ON DELETE CASCADE,
  interest_id bigint REFERENCES interests ON DELETE CASCADE,
  PRIMARY KEY(community_id, interest_id)
) ENGINE = INNODB;
​
DROP TABLE IF EXISTS
  user_interests;
CREATE TABLE user_interests(
  user_id bigint REFERENCES user ON DELETE CASCADE,
  interest_id bigint REFERENCES interests ON DELETE CASCADE,
  PRIMARY KEY(user_id, interest_id)
) ENGINE = INNODB;
​
DROP TABLE IF EXISTS
  messages_community_user;
CREATE TABLE messages_community_user(
  community_id bigint,
  user_id bigint,
  message_id bigint,
  PRIMARY KEY(community_id, user_id, message_id),
  FOREIGN KEY (community_id) REFERENCES community(community_id) ON DELETE CASCADE,
  FOREIGN KEY (user_id) REFERENCES user(user_id) ON DELETE CASCADE,
  FOREIGN KEY (message_id) REFERENCES messages(message_id) ON DELETE CASCADE
) ENGINE = INNODB;
​
DROP TABLE IF EXISTS
  user_user_message;
CREATE TABLE user_user_message(
  message_id bigint,
    user1_id bigint,
    user2_id bigint,
    PRIMARY KEY (user1_id, user2_id),
    FOREIGN KEY (user1_id) REFERENCES user(user_id) ON DELETE CASCADE,
    FOREIGN KEY (user2_id) REFERENCES user(user_id) ON DELETE CASCADE
) ENGINE = INNODB;
`
# Explanation

Our database is a MySQL database that will be hosted on Azure. Each of the create table statements in the DDL creates a separate table. The user table is used to store profile information about a user. The user_to_connection table stores connections for two users. This allows each user to see all of the opposite user's profile information. The employer table stores information about a company. All of this information will be available to be seen publicly by users. The skills table stores many skills for many users. The institution table stores information about educational institutions. This information is available for users to view publicly. The user_employer table contains information referencing users and employers. It stores the companies that users have worked for in the past. This serves as a "work history" field of information for a user. The user_institution contains information referencing users and institutions. It stores the institution(s) that users have attended previously. The user_skills table contains information about a user's skill set. This allows many users to have the same skills, as well as allowing a user to have many skills. 
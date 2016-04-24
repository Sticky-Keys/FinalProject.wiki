## ERD
![](https://raw.githubusercontent.com/Sticky-Keys/FinalProject/master/DDL/LinkInSenior.png)

## DDL
![](https://raw.githubusercontent.com/Sticky-Keys/FinalProject/master/DDL/DDL-1.png)
![](https://raw.githubusercontent.com/Sticky-Keys/FinalProject/master/DDL/DDL-2.png)
![](https://raw.githubusercontent.com/Sticky-Keys/FinalProject/master/DDL/DDL-3.png)


# Explanation

Our database is a MySQL database that will be hosted on Azure. Each of the create table statements in the DDL creates a separate table. 
  * The user table is used to store profile information about a user. 
  * The authentication table stores hashed and salted passwords and login information for the user. This is used to allow future logins of a registered user.
  * The user_to_connection table stores connections for two users. This allows each user to see parts of the opposite user's profile information. 
  * The community table stores information about a prospective retirement community. All of this information will be available to be seen publicly by users. 
  * The feature_user table stores ID and name information for users. 
  * The feature_community table stores ID and name for communities. The messages table stores message and contact information for the user the message is associated with. 
  * The feature table contains ID and name information referenced by other tables. 
  * The reviews table contains information on reviews left by a user. They can mark whether or not they were a confirmed guest at the community, rate it, and give a description.
  * The favorites table stores information on communities favorited by a given user. They can leave notes for their future views of each favorite.
  * The interests table stores a title and ID of a community a user has marked as an interest.   
  * The community_interests table stores information on community_id and interest_id. 
  * The user_interests table stores information on user_id and interest_id. 
  * The messages_community_user table stores information of messages to a community written between a user and a community. 
  * The user_user_message table stores information of messages to a user written by a user.
## ERD


## DDL
![](https://raw.githubusercontent.com/Sticky-Keys/FinalProject/master/DDL-1.png)
![](https://raw.githubusercontent.com/Sticky-Keys/FinalProject/master/DDL-2.png)
![](https://raw.githubusercontent.com/Sticky-Keys/FinalProject/master/DDL-3.png)


# Explanation

Our database is a MySQL database that will be hosted on Azure. Each of the create table statements in the DDL creates a separate table. The user table is used to store profile information about a user. The user_to_connection table stores connections for two users. This allows each user to see all of the opposite user's profile information. The employer table stores information about a company. All of this information will be available to be seen publicly by users. The skills table stores many skills for many users. The institution table stores information about educational institutions. This information is available for users to view publicly. The user_employer table contains information referencing users and employers. It stores the companies that users have worked for in the past. This serves as a "work history" field of information for a user. The user_institution contains information referencing users and institutions. It stores the institution(s) that users have attended previously. The user_skills table contains information about a user's skill set. This allows many users to have the same skills, as well as allowing a user to have many skills. 
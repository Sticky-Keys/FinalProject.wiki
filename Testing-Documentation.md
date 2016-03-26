### Purpose

The purpose of testing the software is to ensure that it meets all of our stated requirements. It also protects the application from acquiring added "features" and removes bugs. Here we map out how we plan to test our software. A table 

## Unit Testing

While unit testing is incredibly helpful and highly valuable when testing individual methods of classes, we do not plan to utilize this form of testing due to lack of experience and knowledge of how to write test suites.

## Integration Testing

This will be our main form of testing. Integration testing allows developers to test the functionality of software as a whole. 

Regarding the database queries:
Before we ensure the functionality of any of these pieces, we will check that the tables do actually exist. Otherwise, everything will crash.

* We will test the ability of users to edit each piece of information in their own personal profile. 

* We will ensure that a user cannot edit another user's profile information.

* We will ensure that a user can only see other non-connected users' name and current place of employment.

* We will ensure that a user connected to another user will be able to view all user profile information. This excludes user_id and user login information. 

* We will ensure that company information is public. However, a company can only edit its own information, so we will test for this.

* We will ensure that Educational Institutions can only edit their own information and no one else's.

* We will ensure that all profile information for Educational Institutions is public. This excludes the ID. 

* We will ensure that a user can connect to multiple users.

  * We will ensure that connection information is updated for both users. 

* We will ensure that a user can add and delete multiple skills. 

* We will ensure that users can navigate through the pages of our web application ensuring application usability.


## Regression Testing

This will come into play after changes have been made to the application. Regression Testing allows us to check that new edits have not broken previously existing functions. 

## User Acceptance Testing

This form of testing allows us to see if our application actually met the requirements that were laid out or not. We plan to allow a few individuals who did not develop this application to test the functionality of it via actual use. Ideally, these individuals would not be software developers. (This gives us better feedback of general usability.) We would like to have other developers view our progress along the way to give us feedback about our implementation.

We plan to prompt users with questions similar to these as they visit each page:
   "What do you think this page is for?"
   "Is there anything you find frustrating?"
   "Is there anything you like or find interesting?"
   "Do you feel something is missing, or that some element on the page is unnecessary?"


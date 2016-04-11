### Purpose

The purpose of testing the software is to ensure that it meets all of our stated requirements. It also protects the application from acquiring added "features" and removes bugs. Here we map out how we plan to test our software. A table 

## Unit Testing

* If a user registers a valid user name and password, their profile should be created in the system and
they should be taken to a page informing them they successfully registered their account.

* If a user registers an invalid user name or password, no account will be created and the user should be
given a message informing them if either their user name or password is invalid, and why.

* If a user leaves a required field blank, inform the user they must fill in the field before they can leave
the page.

* If a user attempts to upload a photo, ensure the photo is a supported file type.

## Integration Testing

This will be our main form of testing. Integration testing allows developers to test the functionality of software as a whole. 

Regarding the database queries:
Before we ensure the functionality of any of these pieces, we will check that the tables do actually exist. Otherwise, everything will crash.

* We will test the ability of users to edit each piece of information in their own personal profile. 

* We will ensure that a user cannot edit another user's profile information.

* We will ensure that a user can only see other non-connected users' name and current place of employment.

* We will ensure that a user connected to another user will be able to view all user profile information. This excludes user_id and user login information. 

* We will ensure that company information is public. However, a company can only edit its own information, so we will test for this.

* We will ensure that a user can connect to multiple users.

* We will ensure that connection information is updated for both users. 

* We will ensure that users can navigate through the pages of our web application ensuring application usability.

* If a user clicks the "register" button, they should be brought to a profile registration page.

* We will go through and test all links. Ensure clicking a link re-directs the user to the appropriate page.

* We will test the search functionality of the system. Type a name, interest group, or community name in the
search bar and see that it returns the desired results.

* When searches are conducted, ensure the tables are created on the database properly by making sure
what is displayed is appropriate (considering filters and data available on the database).

* Test the filters of the search functionality. Make sure that clicking on each filter appropriately orders
the results returned by the search.

*When the search results are no longer being displayed, ensure the tables returned are deleted.


## Regression Testing

This will come into play after changes have been made to the application. Regression Testing allows us to check that new edits have not broken previously existing functions. 

* We will keep duplicates of every previous version of our system.

* If a change causes an error or otherwise breaks the functionality of the system, refer to the backup
systems to test what change was made that resulted in the error.

* We will keep a change log of every difference between versions to have a better idea of where and when
problems might have occurred.

* We will repeat all test cases from previous version testing phase to ensure results are consistent across
versions. Run the same tests under the same circumstances (as much as possible) with the new version.

## User Acceptance Testing

This form of testing allows us to see if our application actually met the requirements that were laid out or not. We plan to allow a few individuals who did not develop this application to test the functionality of it via actual use. Ideally, these individuals would not be software developers. (This gives us better feedback of general usability.) We would like to have other developers view our progress along the way to give us feedback about our implementation.

We plan to prompt users with questions similar to these as they visit each page:
   "What do you think this page is for?"
   "Is there anything you find frustrating?"
   "Is there anything you like or find interesting?"
   "Do you feel something is missing, or that some element on the page is unnecessary?"

* We will let users outside of the group test the system out themselves. Allow users to navigate the web page
and see what they can figure out on their own as a 'guest user' first.

* We will allow users to register a profile without guidance. Monitor how they do and ask if anything can be
done to make the process easier or more accessible.

* We will have users attempt to log in using the profile they created. Get feedback on the interface and decide
to make changes based on popular user opinion.

* We will have users create a sample profile. Have them fill in details about themselves as well as attempt to
upload an image to ensure everything works and they can figure it out with little to no guidance. Ask
about the experience and potentially make changes based on feedback.

* We will allow users to create a community in the system. Let them fill in all the information the text boxes
list. Ask for feedback on ease of use of creating the community.

* We will have users who created communities attempt to modify some elements of the community they
created. Get feedback on how easy or difficult they feel managing the communities with the system is.
Potentially make changes based on feedback.

* We will let users search the website for people based on their name or interests.

* We will let users search the website for communities they might be interested in.

* We will let users see reviews of communities placed by other reviewers, as well as leave a test review of their
own to see how the functionality works.

* We will have users spend time exploring the website based on their searches. Get feedback on whether or not
the information displayed publicly is sufficient or not.

* We will have users follow other users. Show them where the people they follow will be displayed when they
access the website and see how they feel about the set up.

* We will ask users what they think of the system in general, any other changes they would like, and gather
opinions on potential future features of the system.


## Scalability Tests

* We will get as many machines as possible to log on to the system at once.

* If necessary, we will upgrade the system to handle an increased user or data load.


## Penetration Tests

* We will make sure there is protection against SQL injections by testing all text fields that take user input.
Insert potential SQL injection code into those fields and ensure they do not alter any SQL code on the
system.

* We will register test accounts to the system to ensure the passwords of accounts are properly encrypted.

* We will use a different machine to attempt to attack the system in a controlled, safe environment.
# Core Features

## User Story 1: Account
User must have the ability to create an account <br>
**Priority:** High <br>
**Risk:** High <br>
**Story Points:** 5 <br>
## SubStories
* User can create an account with a unique username and password
* User's account is protected and can only be used by the user
* User has the ability to "follow" other users and see what they post
## Task Breakdown
* Make a page for new Users to sign up or existing users to sign in
* Have places for users to put in their information
* Create a place where followers and following can be seen
* Have a place where the users information is stored if they come back
## Acceptance Test:
* Attempt creating an account and confirm that user can relog into it
* All of the users data is still there after logout
* "Follow" another user to see if it works properly
## Class Diagram:
![](https://github.com/Intro-to-SE-Spring-21/Group-10/blob/main/Wiki/UserClass.PNG)
## Sequence Diagram:

## User Story 2: Tweets
User should have the ability to make, edit, and like tweets <br>
**Priority:** High <br>
**Risk:** High <br>
**Story Points:** 5 <br>
## SubStories
* User needs the ability to make a tweet
* User needs the ability to edit said tweet and add to it delete from it
* Tweet needs to be able to be "liked" by other users and the system show it
## Task Breakdown
* Create a textbox/textfield that the user can add words into for a tweet
* That tweet can be posted for other users to see and liked
## Acceptance test
* Create a tweet to see if it will post right
* See if tweet can be tracked back to the user who posted it
* "Like" a tweet to see if it will keep count of who liked it
## Class Diagram:
![](https://github.com/Intro-to-SE-Spring-21/Group-10/blob/main/Wiki/TweetClass.PNG)
## Sequence Diagram:

## User Story 3: Pages
A variety of different Pages should display for the user's interests <br>
**Priority:** Medium <br>
**Risk:** Medium <br>
**Story Points:** 4 <br>
## SubStories
* A main page needs to be shown for the user that has who they follow and what they have posted
* A page needs to be shown that people can find other people 
* A home page needs to be shown that shows what the user themselves have posted
## Task Breakdown
* Create a page for the main user with their own tweets and who has liked them
* Create a section on who follows them and who they follow
* Create an explore page that will get you in touch with users they wouldn't regularly see
## Acceptance Test
* Confirm the homepage works by logging into an account and editing something
* Confirm the explore page works by finding other users through it
## Sequence Diagram:

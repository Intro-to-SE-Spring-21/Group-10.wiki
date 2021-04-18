# Core Features

## User Story 1: Account
User must have the ability to create an account <br>
**Priority:** High <br>
**Risk:** High <br>
**Story Points:** 5 <br>
## Substories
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
## Substories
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
## Substories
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
## User Story 4: Follow & Unfollow
**Priority:** Low <br>
**Risk:** Low <br>
**Story Points:** 3 <br>
## Substories
* A user can navigate to another user and choose to follow/unfollow
* Upon changing the follow status of the user, the page should reflect this change
## Task Breakdown
* Create the functionality to navigate to another user's page
* Using CSS/HTML, allow the user to see the change in status
* Using JS, track and store the change in status
## Acceptance Test
* Confirm that the page visually reflects the change in status
* Confirm that the change in status is properly tracked and stored in the code
## User Story 5: Post Interactions
**Priority:** Low <br>
**Risk:** Low <br>
**Story Points:** 3 <br>
## Substories
* A user can like/dislike posts
* A user can 'retweet' or share a post
## Task Breakdown
* Create buttons for each of the interactions on each of the posts
* Add in functions that allow the post interactions to take place
## Acceptance Test
* Confirm that each post has the appropriate buttons attached
* Confirm that each of the buttons performs the appropriate actions
* Confirm that each of the actions are performed correctly
## User Story 6: Functions
**Priority:** Low <br>
**Risk:** Low <br>
**Story Points:** 3 <br>
## Substories
* Each post should display the amount of likes each post has accumulated
* Each user should be able to view the total number of likes over the account lifetime
## Task Breakdown
* Create code that tallies each like that a post receives
* Display the tallied number of likes in the appropriate post
* Create code that adds up all tallied likes for the respective account
* Create a section in the user's homepage where the total number of likes can be viewed by users
## Acceptance Test
* Confirm that likes are correctly counted and displayed in the correct post
* Confirm that the number of likes from each post a user makes is added to the total number of likes for a specific user
* Confirm that the number accurately displays the accumulated number of likes for a specific user
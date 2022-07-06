# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, name, short bio, profile image, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass.

### Demo User

* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.

### Log Out

* As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying the splash page.

## Tweets

### Create Tweets

* As a logged-in user, I want to be able to post new Tweets.
  * When I'm on the `/new-tweet` page:
    * I can write and submit a new Tweet.
      * So that I can share my thoughts.

### Viewing Tweets

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Tweets.
  * When I'm on the `/tweets` page:
    * I can view the most recently posted Tweets.
      * So that I can read and interact with the thoughts of my friends.

* As a logged-in or logged-out user, I want to be able to view a specific Tweet and its associated Comments and Likes.
  * When I'm on the `/tweets/:id` page:
    * I can view the content of the Tweet, as well as the associated Comments and Likes.
      * So that I can read and add my own thoughts in the Comments.

### Updating Tweets

* As a logged-in user, I want to be able to edit my Tweets by clicking an Edit button associated with the Tweet anywhere that Tweet appears.
  * When I'm on the `/tweets/:id` page:
    * I can click "Edit" to make changes to the Tweet I have posted.
      * So that I can fix any errors I make in my Tweet.

### Deleting Tweets

* As a logged-in user, I want to be able to delete my Tweets by clicking a Delete button associated with the Tweet anywhere that Tweet appears.
  * When I'm on the `/tweets/:id` page:
    * I can click "Delete" to permanently delete a Tweet I have posted.
      * So that I can easily remove it.

## Viewing Comments
* As a logged in or logged out user, I want to be able to view the comments on a tweet.
  * When I'm on the /tweets page:
    * I can view all the comments on each tweet.
    * So that I can read and interact with the thoughts of my friends.
    * As a logged in or logged out user, I want to be able to view a specific tweet and its associated comments and likes.
  * When I'm on the /tweets/:id page:
    * I can view the comments and likes of the tweet.
    * So that I can read and interact with the thoughts of my friends, and add my own thoughts in the comments.

## Updating Comments
* As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with the tweeta nywhere that tweet appears.
  * When I'm on the /tweets/:id page:
    * When I click the "Edit" button a modal confirmation will be shown
    * I can click "Confirm Edit" to make permanent changes to comments I have posted.
      * So that I can fix any errors I make in my comments.

## Deleting Comments
* As a logged in user, I want to be able to delete my comments by clicking an Delete button associated with the tweet anywhere that tweet appears.
  * When I'm on the /tweetd/:id, page:
    * When I click the "Delete" button a modal confirmation will be shown
    * I can click "Confirm Delete" to permanently delete a comment I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## Create Likes
* As a logged in user, I want to be able to like on tweets.
  * When I'm on the /tweets/:id page
    * I can like the tweet.
      * So that I can support the tweet.

## Viewing Likes
* As a logged in or logged out user, I want to be able to view the likes on a tweet.
  * When I'm on the /tweets page:
    * I can view all the likes on each tweet.
    * So that I can see which posts are more popular.
    * As a logged in or logged out user, I want to be able to view a specific tweet and its associated comments and likes.
  * When I'm on the /tweets/:id page:
    * I can view the comments and likes of the tweet.
    * So that I can read and interact with the thoughts of my friends by liking their tweets.

## Deleting Likes
* As a logged in user, I want to be able to delete my likes by clicking an Delete button associated with the tweet anywhere that tweet appears.
  * When I'm on the /tweet/:id page:
    * I can click the like button to permanently delete the like I have posted.
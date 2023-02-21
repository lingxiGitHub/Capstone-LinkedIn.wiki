# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## LinkedIn-Posts

### Create Posts

* As a logged in user, I want to be able to post new post on the Home Page.
  * When I'm on the `/feed` page:
    * I can write and submit a new post.
      * So that I can share my thoughts with my professional networks.

### View Posts

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Posts.
  * When I'm on the `/feed` page:
    * I can view the ten most recently posted posts.
      * So that I can read and interact with the thoughts of my professional networks.

### Update Posts

* As a logged in user, I want to be able to edit my posts by clicking an Edit button associated with the post.
  * So that I can fix any errors I make in my FauxTweets.

### Delete Posts

* As a logged in user, I want to be able to delete my posts by clicking a Delete button associated with the FauxTweet.
  * So that when I realize I shouldn't have publicly said something, I can easily remove it.


## LinkedIn-Messaging

### Create Messages

* As a logged in user, I want to be able to start a new chat and sending/recieving messages with my networks.
  * When I'm on the `/messaging` page:
    * I can pick one friend and start a conversation.
      * So that I can share my thoughts with my friends directly.

### View Messages

* As a logged in _or_ logged out user, I want to be able to view a list of conversations.
  * When I'm on the `/messaging` page:
    * I can view the ten most recently conversations.
      * So that I can read and interact with the thoughts of my professional networks directly.

### Update Messages

* As a logged in user, I want to be able to recall and edit my sent message by clicking an Edit button associated with the message.
  * So that I can fix any errors I make in my messages.

### Delete Messages

* As a logged in user, I want to be able to delete my messsage by clicking a Delete button associated with the message.
  * So that when I realize I shouldn't say something, I can easily remove it.
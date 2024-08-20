# User Stories


## Users


### Sign Up

* As an unregistered and unauthorized User, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.


### Log in

* As a registered and unauthorized User, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized User, I would like an easy to find and clear button on the `/login` page that allows me to visit the site as a Guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal User.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in User, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the homepage displaying recent Games.
      * So that I can easily log out to keep my information secure.

## Reviews

### Create Reviews

* As a logged in user, I want to be able to post new Reviews for the Games that I have purchased.
  * When I'm on the `/games/:gameId` page:
    * I can write and submit either a new positive or negative Review.
      * So that I can share my thoughts with other users.


### Viewing Reviews

* As a logged in _or_ logged out User, I want to be able to view all reviews for all Games.
  * When I'm on the `/games/:gameId` page:
    * I can view all of the posted reviews for that Game.
      * So that I can read and interact with the thoughts of other Users.


### Updating Reviews

* As a logged in User, I want to be able to edit my Reviews by clicking an Edit button associated with the Reviews anywhere that Review appears.
  * When I'm on the `/games/:gameId/:reviewId` or `/users/profile/reviews/:reviewId` pages:
    * I can click "Edit" to make permanent changes to Reviews I have posted.
      * So that I can fix any errors I make in my Reviews.


### Deleting Reviews

* As a logged in User, I want to be able to delete my Reviews by clicking a Delete button associated with the Review anywhere that Review appears.
  * When I'm on the `/games/:gameId/:reviewId` or `/users/reviews/:reviewId` pages:
    * I can click "Delete" to permanently delete a Review I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.

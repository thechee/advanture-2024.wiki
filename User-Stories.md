# User Stories

## Users

### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the signup modal:
    - I would like to be able to enter my email, first name, last name, and preferred password, password confirmation and a profile image file on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

### Log in
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the login modal:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

### Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the signup and login modals to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the signup or login modals:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to the splash page displaying a search area, a large image and some browsing options.
      - So that I can easily log out to keep my information secure.

## 1. Vans

### Create Vans
- As a logged in user, I want to be able to post a new van.
  - When I'm on the /new-van page:
    - I can enter all the data required and submit a new van, along with images.
      - So that I can rent out my van to other users.

### Viewing Vans
- As a logged in or logged out user, I want to be able to view a selection of vans.

- When I'm on the /vans page:
  - I can view a map centered on my location, showing nearby vans on the left hand side.
    - So that I can browse available vans that I can rent.
- As a logged in or logged out user, I want to be able to view a specific van
  - When I'm on the /vans/:id page:
    - I can view the van's images, features, price and its associated ratings and reviews.
      - So that I can request to book it and add my own ratings and reviews after a booking period.

### Updating Vans
- As a logged in user, I want to be able to edit my vans by clicking an Edit button associated with the van anywhere that van appears.
  - When I'm on the /vans, /vans/:id, or /vans/manage pages:
    - I can click "Edit" to make permanent changes to the vans.
      - So that I can fix any errors with my van.

### Deleting Vans
- As a logged in user, I want to be able to delete my vans by clicking a Delete button associated with the van anywhere that van appears.
  - When I'm on the /vans, /vans/:id, or /vans/manage pages:
    - I can click "Delete" to permanently delete a van I have posted.
      - So that I can easily remove it from the app.


## 2. Reviews

### Create Reviews
- As a logged in user, I want to be able to post new reviews on vans.
  - When I'm on the /vans/:id page:
    - I should be able to click on the "leave a review" button.
      - I can write and submit a new review on a van.
        - So that other users can see my review of the van.

### Viewing Reviews
- As a logged in or logged out user, I want to be able to view a selection of the most recent reviews on a van.
  - When I'm on the /vans/:id page:
    - I can view the five most recently posted reviews.
      - So that I can read reviews about the van and host.

### Updating Reviews
- As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with the review.
  - When I'm on the /vans/:id, or /reviews/manage pages:
    - I can click "Edit" to make permanent changes to reviews that I have posted.
      - So that I can fix any errors I make in my reviews.

### Deleting Reviews
- As a logged in user, I want to be able to delete my reviews by clicking a Delete button associated with the review.
  - When I'm on the /vans/:id, or /reviews/manage pages:
    - I can click "Delete" to permanently delete a review I have posted.
      - So that I can remove it from the app.
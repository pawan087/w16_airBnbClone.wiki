# MVP List
airBnBClone, Airbnb clone, is a website where users can book accommodations around the world.

## New account creation, login, and guest/demo login
* Users can sign up, log in, and log out.
* Users can use a demo log in to try the site.
* Users can't use certain features without logging in (like booking a spot or leaving a review for a spot).
* Logged in users are directed to main/splash page where they can search for bookings based off their criteria
* Logged out users are directed to the main/splash page, login/sign-up, and search bar 

## A production README file for your GitHub repository containing
* Brief explanation of what the app is and does
* Link to live site
* Link to wiki docs
* Discussion of technologies used
* Discussion of two features that show off the team’s technical abilities
* Discussion of both challenges faced and the way the team solved them
* Code snippets to highlight the best code

## Hosting on Heroku

## Make an accommodation (CRUD)
* Button to direct user to a bookings page 
* If user is not logged in, buttons should not work; redirect to log in
* User can only click book once (validator) (query under database - if they already did it, do not allow)
* If a button has been clicked (already booked by user), there should be color indication.
* Pressing the button again will undo it (cancel booking)
* Pressing the opposite button will undo the previous button
* User without an account does not have access

## Leave a review (CRUD)
* On the specific spot's page, have an review box at the bottom with a submit button
* User without an account do not have access 

## Search for Bookings
* Searches based on booking availability and location 
* Upon submitting, user is redirected to a page with all available spots

## Bonuses
* Mapping (google maps, etc.)
* Bonus: User being able to add a new spot
* Bonus: User being able to edit an owned spot
* Bonus: User being able to edit a review
* Bonus: Search filtration (by price, location, etc.)

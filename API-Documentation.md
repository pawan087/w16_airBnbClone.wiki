# API-Routes
This web app uses the following API routes to interact with the webpage without the need to refresh.

## Logging In
* As a logged out user, I want to be able to log-in through the log-in modal through the navbar available throughout the website
* * `PUT /api/session`

## Search
* As a logged in or logged out user, I want to be able to search for spots based off my criteria 
* * `PUT /api/search`

## Booking
* As a logged in user, I want to be able to make a booking at the booking detail page.
* * `POST /api/booking`

## Reviews
* As a logged in user, I want to be able to write a review on the booking detail page.
* * `POST /api/reviews`
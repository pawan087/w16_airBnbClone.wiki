# User-facing routes

## `/`
This page displays the splash page, as well as a navigation bar with login/signup or logout buttons as well as accommodation search functionality. 
An accommodation criteria can be created within the navigation bar which will redirect the user to the search page.
* `GET /`
* `GET /booking/:id`

## `/signup`
This page displays a signup form.
* `GET /signup`
* `POST /signup`

## `/bookings`
This page displays a logged in user's bookings, as well as a navigation bar with login/signup or logout buttons as well as search functionality.
* `GET /bookings

## `/bookings/:id`
This page displays individual questions with associated answers and votes, as well as a navigation bar with a question button, login/signup and/or logout buttons. If the logged in user owns the question, this page also displays an update and delete button. Logged in users can vote on the answers on this page, and can post answers. The logged in owners of those answers can update or delete them.
* `POST /questions/:id/votes`
* `POST /answers/:id/votes`
* `PUT /questions/:id`
* `POST /answers`
* `PUT /answers/:id`
* `DELETE /answers/:id`
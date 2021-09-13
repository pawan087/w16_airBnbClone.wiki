# User-facing routes

## `/`

Home

* `GET /spot/:id`
* `GET /signup`
* `POST /api/session`
* `POST /api/search`
* `DELETE /api/session`

## `/signup`

Sign up form

* `POST /api/users`
* `POST /api/session`
* `POST /api/search`

## `/results`

Search results page

* `GET /signup`
* `POST /api/session`
* `POST /api/search`
* `GET /spot/:id`
* `DELETE /api/session`

## `/bookings`

Users current bookings

* `POST /api/search`
* `GET /spot/:id`
* `DELETE /api/session`
* `DELETE /api/booking`

## `/myspots`

Spots user owns (if any)

* `POST /api/search`
* `GET /spot/:id`
* `DELETE /api/session`
* `DELETE /api/spots/delete`

## `/spots`

Page to explore all spots on airBnbClone

* `POST /api/search`
* `GET /signup`
* `GET /spot/:id`
* `DELETE /api/session`

## `/spot/:id`

Individual spots detail page

* `GET /signup`
* `POST /api/session`
* `POST /api/search`
* `POST /api/booking`
* `POST /api/reviews`
* `DELETE /api/session`
* `DELETE /api/booking`
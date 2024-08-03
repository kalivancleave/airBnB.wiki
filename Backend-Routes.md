# Routes
each route should be proceeded with '/api'

## User Authentication and Authorization
* `/users/:id` 'GET' returns the current user info
* `/users/login` 'POST' logs in a current user
* `/users/signUp` 'POST' creates a new user, logs them in as the current user, and returns the current user's info

## Spots
* `/spots` 'GET' returns all spots
* `/users/:userId/spots` 'GET' returns all the spots owned(created) by the current user
* `/spots/:id` 'GET' returns the details of a spot
* `/spots` 'POST' creates and returns a new spot
* `/spots/:spotId/images` 'POST' create and return a new image for a spot specified by id
* `/spots/:id` 'PUT' updates and returns an existing spot
* `/spots/:id` 'DELETE' deletes an existing spot

## Reviews
* `/users/:userId/reviews` 'GET' returns all the reviews written by the current user
* `/spots/:spotId/reviews` 'GET' returns all the reviews that belong to a spot specified by id
* `/spots/:spotId/reviews` 'POST' create and return a new review for a spot specified by id
* `/reviews/:id` 'POST' create and return a new image for a review specified by id
* `/reviews/:id` 'PUT' update and return an existing review
* `/reviews/:id` 'DELETE' delete an existing review

## Bookings
* `/users/:userId/bookings` 'GET' return all the bookings that the current user has made
* `/spots/:spotId/bookings` 'GET' return all the bookings for a spot specified by id
* `/spots/:spotId/bookings` 'POST' create and return a new booking from a spot specified by id
* `/bookings/:id` 'PUT' update and return an existing booking
* `/bookings/:id` 'DELETE' delete an existing booking

## Images
* `/spots/:spotId/images/:imageId` 'DELETE' delete an existing image for a spot
* `/reviews/:reviewId/images/:imageId` 'DELETE' delete an existing image for a review
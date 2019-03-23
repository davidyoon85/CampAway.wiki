# Backend Routes

## HTML

GET / StaticPagesController#root

## API Endpoints

### Users:

* POST /api/users - sign up

### Session:

* POST /api/session - login
* DELETE /api/session - logout

### Listings:

* GET /api/listings - returns relevant listings
* GET /api/listings/:id - returns a listing
* POST /api/listings/:id/bookings - create a booking

* Bookings:

G* ET /api/bookings - returns user's bookings
* GET /api/bookings/:id - returns a booking
* DELETE /api/bookings/:id - remove a booking
* PATCH /api/bookings/:id - update a booking

### Reviews:

* POST /api/review - creates a review
* GET /api/reviews/:reviewId - returns a review
* PATCH /api/reviews/:reviewId - edit a review
* DELETE /api/reviews/:reviewId - delete a review